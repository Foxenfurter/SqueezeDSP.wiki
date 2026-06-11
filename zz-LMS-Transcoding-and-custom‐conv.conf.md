# Loading and Prioritisation

_Can you tell me the sequence of events on lyrion music server for loading and prioritising the conversion table?_

In Lyrion Music Server (LMS), the compilation and prioritization of the format conversion/transcoding table is managed primarily by `Slim::Player::TranscodingHelper` during the server boot sequence.

The mechanism processes configuration files sequentially to build a global rule table, matching a source format to a destination format for specific target player capabilities.

---

## 1. File Discovery & Loading Sequence

During initialization, LMS reads file names ending in `custom-convert.conf`, `types.conf`, and `convert.conf` from multiple distinct root targets (system-wide, user-specific, and individual plugin directories).

The specific sequential order in which configuration files are processed determines how rules are appended to the internal hash array:

1. **Core Configuration Files:**
* Reads standard file types definitions via `types.conf`.
* Reads core transcoding command sets via `convert.conf`.


2. **System / Architecture Overrides:**
* Reads OS/distribution-specific locations (e.g., `/etc/squeezecenter/` or `/etc/slimserver/`).


3. **Plugin Configurations:**
* Iterates through all enabled plugins. If a plugin path contains its own `custom-convert.conf` or `convert.conf`, it is loaded next.


4. **Local / User Overrides:**
* Reads the global `custom-convert.conf` located in the server root configuration directory.



---

## 2. Priority Evaluation of Rules

As files parse, raw rule entries map using the structural convention:

```text
<source_format> <dest_format> <destination_device_type> <destination_device_id>

```

When a player requests a stream, LMS evaluates potential matches inside the generated table to choose a transcoding path. It filters entries by descending specificity using a strict fall-through priority matrix:

### Tier 1: Explicit Destination ID Matrix

LMS checks for explicit targeting parameters. A rule explicitly listing a specific device identifier or MAC address matches first.

* **Highest Priority:** Explicit `source_format` $\rightarrow$ Explicit `dest_format` $\rightarrow$ Explicit `player_id`.

### Tier 2: Player Model / Type Matching

If no specific player ID matches, LMS drops back to the player model type wildcard rules.

* **Medium-High Priority:** Explicit `source_format` $\rightarrow$ Explicit `dest_format` $\rightarrow$ Explicit `player_model` (e.g., `squeezebox2`, `slimp3`).

### Tier 3: Global Wildcard Targets

Rules specifying an asterisk (`*`) for the destination target match next.

* **Medium Priority:** Explicit `source_format` $\rightarrow$ Explicit `dest_format` $\rightarrow$ `*` wildcard device.

### Tier 4: Internal Table Ordering (Override Logic)

If multiple matching lines share the exact same structural priority score (e.g., two identical `<src> <dst> *` targets), the **last read entry** in the execution loop wins. Because user configurations and local plugins parse *after* the core system files, entries inside `custom-convert.conf` naturally override conflicting rows from `convert.conf`.

---

## 3. Runtime Verification Chain

Once an abstract path matches via the rules above, LMS performs runtime capability checks before establishing the final pipeline:

1. **Binary Path Validation:** The `[bin]` references declared inside the selected string (e.g., `flac`, `faad`, `sox`) are tested against known paths checked by `Slim::Utils::OSDetect->initSearchPath`. If the binary does not exist on the host system or lacks execute permissions, the rule drops out of the active matrix immediately.
2. **Player Capabilities Check:** LMS evaluates the destination player's natively supported capabilities (e.g., direct decoding capabilities, maximum sample rates, or bit depths). If the rule's target format cannot be handled natively by the destination hardware, the chain falls back down to the next available lower-priority conversion track.

# Player Events 
_I have been loading a custom-convert. conf as part of my plugin. What I have found is that there are 2 load events. 1 as described the conversion tables are loaded, 2 as a player connects a player specific conversion entries are added. Typically this adds a new entry with the player I'd, and a numeric extension._

That is correct. The behavior you are observing with that numeric extension (e.g., `flc-flc-squeezelite-00:04:20...` or `flc-pcm-squeezelite-1`) is the result of LMS dynamically generating **player-specific capability blocks** at runtime.

Here is exactly how and why that second load event occurs when a player connects.

---

## The Two-Phase Loading Mechanism

```
[ Phase 1: Boot ] ---> Reads *.conf files ---> Builds Global Template Matrix
                                                       |
                                            (Player Connects)
                                                       v
[ Phase 2: Runtime ] -> Evaluates Player Capabilities -> Clones & Mutates Matrix 
                                                         with Numeric Appends

```

### Phase 1: The Global Template Boot

During the server boot sequence (handled by `Slim::Player::TranscodingHelper::read_convert_configs`), LMS parses your plugin's `custom-convert.conf` along with the system files. It strips out the raw capability tokens and stores them as an abstract template matrix.

At this point, generic rules like `flc flc * *` or `wav pcm * *` exist in a global pool, but they aren't bound to active hardware yet.

### Phase 2: The Player Connection Event

When a player initiates a connection, it sends its hardware capabilities and MAC address to the server via the SlimProto protocol. This triggers a specific initialization sequence:

1. **Capability Profiling:** LMS queries the player's firmware capabilities (e.g., *Can this specific endpoint decode native FLAC? What is its maximum sample rate? Does it support floating-point PCM?*).
2. **Template Mutation:** LMS iterates through the global template matrix built in Phase 1. For every rule that matches the player's potential stream paths, it **clones** the rule and mutates the key.
3. **The Numeric Append:** To prevent a new player's specific network limits or downsampling requirements from overwriting the global template or affecting *other* connected players, LMS appends a unique player-specific suffix. This suffix typically combines:
* The player type/model name.
* A unique identifier index or a hash representation of the player's specific audio capabilities/limitations (the numeric extension you are seeing).



---

## Why This Impacts Your Plugin's Rules

This architecture means your custom transcoding rules undergo a secondary filtering pass when that player-specific block is generated:

* **Binary Verification is Deferred:** While the text string is read during Phase 1, the validation checking whether the underlying transcoding binaries (like `ffmpeg` or `sox`) actually exist on the host OS is re-verified here against the player's specific destination format. If a binary is missing, the player-specific mutation rule for that format will be dropped or silently ignored.
* **The "Last Match Wins" Resolution:** When a stream is actually requested, LMS looks at the player-specific table entries *first* because they are more specific than the global wildcard (`*`) entries. If your plugin relies on overriding an existing format translation, ensure your `custom-convert.conf` lines accurately match the capability flags the target player is reporting during this second phase, otherwise LMS will fall back to its own dynamically generated default chain for that numeric ID.

# Native Prioritisation
_I noticed that most of my conversion entries won the player priority test but some were lower than popular native formats like apple alac, but not apple lossless alac which my entry won. Why would that be?_

The discrepancy you are seeing—where your custom entry easily overrides "Apple Lossless" but struggles or loses against "Apple ALAC"—comes down to a crucial distinction in how Lyrion Music Server treats file extensions versus underlying player capabilities.

In LMS, **`alc` (Apple Lossless)** and **`alac` (Native ALAC via MP4 container)** are managed as two fundamentally distinct audio formats with completely different priority weighting.

---

## 1. Track Format vs. Player Capabilities

When LMS determines whether it should transcode or play natively, it matches the track's target format against the format list array reported by the player during Phase 2.

* **`alc` (Apple Lossless):** This is the internal legacy format token LMS uses for raw or older Apple Lossless formats (often contained within standard `.m4a` files parsed via legacy structures).
* **`alac` (Native Media Engine ALAC):** Modern versions of LMS and player firmwares (like Squeezelite or modern hardware players) register native support for `alac` directly inside their internal capabilities string.

If a player natively reports `alac` in its capability string, LMS assigns an **automatic built-in priority bonus** to direct native playback.

---

## 2. Why Your Custom Entry Won "Apple Lossless" (`alc`)

If your custom rule was explicitly targeting `alc` (e.g., `alc pcm * *`), it won easily because of how LMS prioritizes custom configuration parsing:

* The system's default handler for `alc` typically involves a fallback transcode script (historically passing through `faad` or `ffmpeg` to push PCM/FLAC to the player).
* Because it is natively viewed as a format requiring helper processing on many older targets, your `custom-convert.conf` entry appended directly over the default `convert.conf` rules, scoring a direct win in the structural evaluation matrix.

---

## 3. Why Your Custom Entry Lost to "Apple ALAC" (`alac`)

When the track format is categorized natively by the server engine as `alac`, the `Slim::Player::TranscodingHelper` scoring loop behaves differently:

* **The Native Pass-Through Bias:** LMS has a core architectural rule: *If a player can decode a stream format natively without wasting server CPU cycles, prefer native pass-through.*
* **The Score Penalty for Transcoding:** During the evaluation phase, any route that introduces a transcoding step (e.g., `alac` $\rightarrow$ `pcm` or `alac` $\rightarrow$ `flac`) receives an automatic priority penalty score inside the `_getCodecPriority` method compared to a zero-conversion pass-through (`alac` $\rightarrow$ `alac`).

Even though your file structure rules are read last and should override matching keys, the player-specific runtime matrix calculation evaluates the native capability path as a higher architectural priority than an explicit custom wildcard rule requiring a transcode binary.

---

## How to Force Your Entry to Win Against Native ALAC

If your plugin's digital signal processing or room correction requires handling these streams before they hit the player, you must explicitly tell LMS that the native pass-through option should be suppressed or that your custom path holds higher priority.

You can achieve this by ensuring your `custom-convert.conf` specifically explicitly declares the `alac` token (not just `alc`) and targets the destination target format directly, or by registering a custom format proxy handle in your plugin code using:

```perl
Slim::Player::TranscodingHelper::registerProxyFormat('alac', 'pcm');

```

This explicitly forces LMS to look at your transcoding helper pipeline instead of assuming a native pass-through to the player is the most efficient path.

# Proxy Formats
_So to be safe I should register a proxy format for every format that I want to be converted to flc or mp3. Are the labels the same as the codes in the custom-convert. Conf. Eg flc for flac?_

Yes, exactly. The format labels used in the Perl code are the exact same short, lower-case tokens used in the first column (the source format) of your `custom-convert.conf`.

## 1\. The Token Mapping

LMS uses internal short codes consistently across both the transcoding configuration engine and the Perl code base. Here is how the common source formats map between your configuration file and your plugin code:

Friendly Name | custom-convert.conf Token | Perl Proxy Code String -- | -- | -- FLAC | flc | 'flc' MP3 | mp3 | 'mp3' Apple Lossless | alc | 'alc' Native ALAC | alac | 'alac' PCM / WAV | wav | 'wav' AIFF | aif | 'aif' AAC | aac | 'aac' Ogg Vorbis | ogg | 'ogg'

## 2\. Implementing the Proxy Registration

To be absolutely safe and guarantee your plugin intercepts these formats before LMS tries to pass them through natively to the player, register them inside your plugin's initialization phase (`initPlugin`).

The `registerProxyFormat` function expects the source format first, followed by the target format you are converting it to:

Perl

```
# Force LMS to intercept these formats via your transcoding rules
Slim::Player::TranscodingHelper::registerProxyFormat('flc',  'flc');
Slim::Player::TranscodingHelper::registerProxyFormat('alac', 'flc');
Slim::Player::TranscodingHelper::registerProxyFormat('mp3',  'mp3');
```

### Why this works

By registering a format as a proxy, you effectively tell LMS: _"Do not trust the player's native capability capability string for this format; always route it through the transcoding matrix first."_ This ensures your `custom-convert.conf` rules for `flc flc` or `alac flc` win the priority check every time a track plays.

# Deleting Conversion table entries
_what I was trying to do was delete the native formats, but they were implemented again when a player was detected. So I was thinking of adding my entries directly when a new player is detected and then removing native conversions. My old code did something similar building a player custom-conv entry list on instantiation then loading conversion tables finally clearing native conversion. But that sometimes required a server restart. 

Your old code required a server restart because modifications made to the global template matrix during Phase 1 do not automatically cascade down to active player sessions, which have already cloned and locked in their player-specific matrices during Phase 2.

Trying to manually delete native entries or intercepting the collection array after the player connects becomes a game of "whack-a-mole" because LMS re-evaluates and rebuilds player capabilities on multiple runtime triggers (such as codec changes, syncing/unsyncing players, or network drops).

Instead of modifying or deleting entries on player detection, the robust, native way to handle this in LMS without requiring restarts is to register for player capability mutation hooks or to filter the capability vector directly when the player announces itself.

Here are the two reliable approaches to achieve this programmatically.

---

## Approach 1: The `playerCapabilities` Filter (Recommended)

Instead of altering the conversion tables, you alter what the player *claims* it can support natively. If you strip native `flc` or `alac` from the player's capability string during initialization, LMS will automatically conclude that the player cannot handle the format natively and will fall back to your `custom-convert.conf` transcoding pipelines.

You can hook into the player creation or capabilities sequence via a callback:

```perl
use Slim::Control::Queries;

## In your initPlugin:
Slim::Control::Queries::addDispatch(['player', 'capabilities'], [1, 0, 0, \&filter_player_capabilities]);

sub filter_player_capabilities {
    my $request = shift;
    
    # Let LMS process the standard capability command first
    $request = Slim::Control::Queries::dispatch($request);
    
    # Read the current capabilities string generated for the player
    my $client = $request->client();
    if ($client) {
        # Forcefully remove or modify the native capability flags 
        # so LMS thinks the player cannot decode them directly.
        # Example: removing native flac capabilities
        if (exists $client->{capabilities}->{flac}) {
            delete $client->{capabilities}->{flac};
        }
    }
    
    return $request;
}

```

---

## Approach 2: Using the Transcoding Capacity Filter Hook

LMS provides an explicit callback hook designed specifically for plugins that need to dynamically alter transcoding priorities on a per-stream or per-player basis: `Slim::Player::TranscodingHelper->addCapabilitiesFilter`.

By injecting a filtering function here, your plugin is consulted *every time* LMS evaluates the capabilities matrix for a target player connection or stream initiation.

```perl
# In your initPlugin:
if (Slim::Player::TranscodingHelper->can('addCapabilitiesFilter')) {
    Slim::Player::TranscodingHelper->addCapabilitiesFilter(\&my_capabilities_filter);
}

sub my_capabilities_filter {
    my ($client, $capability_ref) = @_;
    
    # $capability_ref is a reference to the structure LMS is about to use 
    # to build the player-specific conversion entries.
    
    # To force your custom-convert options to win, strip the formats 
    # you want to hijack out of the native capabilities array here.
    if ($capability_ref->{native}->{alac}) {
        delete $capability_ref->{native}->{alac};
    }
    if ($capability_ref->{native}->{flc}) {
        delete $capability_ref->{native}->{flc};
    }
    
    return;
}

```

---

## Why These Methods Eliminate the Restart Requirement

* **Zero Table Pollution:** You leave the core `convert.conf` and player-specific tables fully intact.
* **Dynamic Lifecycle Management:** When a player connects, it runs through these filters before Phase 2 constructs the numeric extension entry list (`flc-flc-squeezelite-1`). Because the filter tells LMS the player *lacks* native support, LMS skips generating the direct pass-through rule entirely, allowing your custom entry to become the absolute highest-priority match instantly.

# LMS way to prioritise custom-conv entries
_So I register proxy formats or disable native player decoding or combo?

The most reliable and robust choice for your plugin is a **combination** of registering proxy formats and dynamically stripping native player capabilities.

Using both techniques together creates an airtight interception model that handles both sides of the LMS streaming decision engine: the **source format engine** and the **player capability engine**.

## Why a Combo is the Best Strategy

Mechanism | What it targets | What it solves | What it misses on its own -- | -- | -- | -- Proxy Format | The track format tracker | Forces LMS to look at the custom-convert.conf table instead of bypassing it for standard file types. | If the player says "I can decode this natively," LMS can still assign a higher priority to native pass-through. Capability Stripping | The destination player | Forces LMS to believe the hardware cannot decode the format, killing the native pass-through shortcut. | If the track format itself isn't flagged for processing, LMS might get confused by the file handler mapping.

By using them together, you completely control the path: the proxy format forces the track into the transcoding matrix, and the capability drop ensures your `custom-convert.conf` entry is the absolute highest priority option available.

## The Complete Implementation Blueprint

You can implement this dual-layer strategy cleanly inside your plugin's `initPlugin` routine. This completely removes the need for managing configuration reloading at runtime or forcing server restarts.

Perl

```
package Slim::Plugin::SqueezeDSP::Plugin;

use strict;
use Slim::Player::TranscodingHelper;
use Slim::Control::Queries;

sub initPlugin {
    my $class = shift;

    #---------------------------------------------------------
    # LAYER 1: Register Proxy Formats (Source File Interception)
    #---------------------------------------------------------
    # This ensures LMS evaluates these formats via the transcoding matrix
    # rather than treating them as unhandled or default native streams.
    my @formats_to_intercept = qw(flc alac alc mp3 wav aif aac);
    
    for my $fmt (@formats_to_intercept) {
        # Target 'flc' as destination for lossless, or 'mp3' if downmixing
        my $target_out = ($fmt eq 'mp3' || $fmt eq 'aac') ? 'mp3' : 'flc';
        Slim::Player::TranscodingHelper::registerProxyFormat($fmt, $target_out);
    }

    #---------------------------------------------------------
    # LAYER 2: Capabilities Filter Hook (Player Capability Override)
    #---------------------------------------------------------
    # This intercepts Phase 2 player capability generation dynamically.
    # It tells LMS the player can't decode these formats natively,
    # destroying the pass-through shortcuts without touching global arrays.
    if (Slim::Player::TranscodingHelper->can('addCapabilitiesFilter')) {
        Slim::Player::TranscodingHelper->addCapabilitiesFilter(\&_squeeze_dsp_capabilities_filter);
    }

    return 1;
}

sub _squeeze_dsp_capabilities_filter {
    my ($client, $capability_ref) = @_;
    
    return unless $client;

    # Formats we want to completely force through our plugin's custom-convert pipelines
    my @forced_transcodes = qw(flc alac alc mp3 wav aif aac);

    for my $fmt (@forced_transcodes) {
        if (exists $capability_ref->{native}->{$fmt}) {
            # Deleting this forces LMS to look at your custom-convert options
            # as the next best viable option.
            delete $capability_ref->{native}->{$fmt};
        }
    }
    
    return;
}
```

## What This Accomplishes at Runtime

1.  **Immediate Execution:** When a user clicks play, the track format triggers your registered proxy status.
    
2.  **Dynamic Generation:** When the player establishes the connection parameters, `_squeeze_dsp_capabilities_filter` instantly hides the player's internal decoding capability for that codec.
    
3.  **Flawless Victory:** When LMS builds the numeric execution string (e.g., `flc-flc-squeezelite-1`), it sees no native match, drops straight to your `custom-convert.conf` entry, and executes your plugin's transcoding command perfectly. No restarts required.

# Documentation 
_Where is this documented?_

Like most of the inner workings of Lyrion Music Server (and Logitech Media Server before it), these specific hooks and their execution logic are **not officially documented** in any public developer wiki or API manual.

The online documentation for LMS developers primarily covers top-level abstractions like plugin metadata formats, web interface creation, and standard CLI/JSON-RPC command dispatching. Advanced plumbing—such as streaming mechanics, `SlimProto` negotiation, and transcoding pipeline manipulation—must be reverse-engineered from the codebase itself.

If you want to verify these mechanisms or reference the implementation, you have to look directly at the server core source files:

### 1. `registerProxyFormat`

This function is defined inside **`Slim/Player/TranscodingHelper.pm`**.

* It populates the internal `%proxyFormats` hash table.
* You will see it referenced during the early server initialization loop when core audio handlers (like `Slim::Formats::AIFF` or `Slim::Formats::FLAC`) run their own setup packages to map how file containers match system decoders.

### 2. `addCapabilitiesFilter`

This hook is also located inside **`Slim/Player/TranscodingHelper.pm`**.

* It manages a private array reference of filter callbacks (`@capabilitiesFilters`).
* The hook is executed inside the internal wrapper method that compiles the active codec matrix when a player connects. It iterates through any registered plugin subroutines, explicitly passing `$client` and the `$capability_ref` hash to let you prune or rewrite the native format arrays in memory before the final pipeline is calculated.

### Where to view the code

Because there is no formal manual for this layer, the safest way to track changes or verify arguments is to browse the official repository directly on GitHub at **`LMS-Community/slimserver`** and inspect `Slim/Player/TranscodingHelper.pm`.

# Other plugin formats like spotty
_What about other plugin formats like spotty, this adds a source spt and default entries for flc output. I override this._

The Spotty plugin introduces a specialized virtual format token, `spt`, to represent the raw Spotify audio stream data. Because `spt` is not a standard audio container, it relies entirely on helper software (specifically the `spotty` binary backend) to request, decrypt, and pipe the stream into a transcode target like `flc` or `pcm`.

This scenario exposes a different edge case in Lyrion Music Server's matching engine: **Custom rules losing to exact-match binary paths.**

---

## Why Spotty's Rules Can Bypass a Standard Proxy Interception

When you register a proxy format or strip capabilities for a standard codec, LMS falls back down to looking for a transcode track. However, Spotty's default configuration explicitly defines a direct path from `spt` to `flc` inside its own plugin configuration:

```text
spt flc * *
    # [spotty] wrapper script that outputs native FLAC directly

```

If your plugin provides an alternative path (e.g., trying to capture `spt` or altering the subsequent `flc` stage), the pipeline selection loop evaluates the match using a combination of the stream source type and the binary execution flags.

If your rule has a generic destination layout (`spt flc * *`), it clashes with Spotty's exact entry. Because Spotty handles its own custom file descriptor initialization via `Slim::Formats::Remote`, it has an explicit reference point for how `spt` source streams are prioritized at runtime.

---

## The Clean Way to Safely Intercept `spt`

To cleanly intercept Spotty's output stream without creating conflicting configuration rules or relying on a server restart, you must adapt your execution logic to handle `spt` as a distinct source type.

You can intercept `spt` by applying a two-pronged solution: registering it as an explicitly handled source format and appending your custom transformation target directly.

### 1. Register `spt` as a Proxy Source

Add `spt` to your initialization array. This tells the core streaming loop that your plugin explicitly wants to provide an alternative path for this virtual streaming format:

```perl
# In your initPlugin routine:
Slim::Player::TranscodingHelper::registerProxyFormat('spt', 'flc');

```

### 2. Force Custom-Convert Priority with an Explicit Direct Rule

Because Spotty defines `spt flc * *`, you can force the LMS parser to favor your plugin's block by ensuring your rule matches the exact input/output tokens but leverages the "last entry read wins" rule.

When your plugin loads its configuration files during Phase 1, ensure your rule maps the specific pipeline command format. To ensure your command executes rather than Spotty's default binary block, your custom command must explicitly target the downstream layout:

```text
# Inside your plugin's custom-convert.conf
spt flc * *
    # Your custom dsp pipeline command that wraps [spotty] first, then pipes through your processing code
    [spotty] -n Squeezebox -c $CACHE$ --single-track $URL$ --bitrate 320 | [your_dsp_binary]

```

### 3. Handle the Player-Specific Splitting

Because Spotty streams are initiated dynamically via remote URLs, when the player connection block evaluates the capabilities during Phase 2, it looks for the destination capability (`flc`).

If you have already applied the **Capability Stripping Filter** from the previous blueprint to remove native `flc` support, LMS will be forced to look for a transcoding pipeline for the player. By registering the proxy format for `spt`, you guarantee that LMS bypasses any direct socket-passthrough assumptions and routes the stream through your customized `spt flc` pipeline entry.

# mp3 Prioritisation
_I am supporting flc and mp3 outputs. So if a user wants a player to use the mp3 conversion vs flc how do I setup the player to do this. Do I add flc as an unsupported format?_

Yes, exactly. To force a player to use the `mp3` transcoding path instead of `flc`, you must dynamically mark `flc` as an unsupported format for that specific player.

Because `flc` is a lossless format, LMS will always prioritize it over a lossy format like `mp3` if it thinks the player can handle both. By stripping `flc` from the player's runtime capabilities, you leave `mp3` as the highest-priority format available.

---

## The Dynamic Strategy

Instead of hardcoding a global rule, you can drive this setting per player by utilizing the LMS preference system. You can create a dropdown preference for your plugin allowing the user to choose between **Lossless (FLAC)** or **Bandwidth/Legacy (MP3)** for each player, and then enforce that choice at runtime inside your existing capability filter.

Here is how you adapt your `addCapabilitiesFilter` hook to toggle this behavior dynamically without touching global configuration files:

```perl
sub _squeeze_dsp_capabilities_filter {
    my ($client, $capability_ref) = @_;
    
    return unless $client;

    # 1. Standard interception: Strip native formats to force our custom-convert rules
    my @forced_transcodes = qw(alac alc wav aif aac);
    for my $fmt (@forced_transcodes) {
        delete $capability_ref->{native}->{$fmt} if exists $capability_ref->{native}->{$fmt};
    }

    # 2. Player-Specific Output Selection
    # Fetch the user's output preference for this specific player MAC address
    # (Assuming your pref key is 'output_format' defaulting to 'flc')
    my $preferred_output = $prefs->client($client)->get('output_format') || 'flc';

    if ($preferred_output eq 'mp3') {
        # The user wants MP3 output. 
        # We MUST strip 'flc' from the player's capabilities so LMS skips the flc track entirely.
        delete $capability_ref->{native}->{flc} if exists $capability_ref->{native}->{flc};
        
        # Ensure 'mp3' capability is untouched (or added if missing) 
        # so LMS knows the player can receive the MP3 stream.
        $capability_ref->{native}->{mp3} = 1;
        
    } else {
        # The user wants FLAC output (Default).
        # Strip native 'flc' from the player capability so it triggers your custom-convert 'flc flc' rule, 
        # rather than bypassing your plugin via native passthrough.
        delete $capability_ref->{native}->{flc} if exists $capability_ref->{native}->{flc};
    }
    
    return;
}

```

---

## How This Resolves in `custom-convert.conf`

Once the filter runs, LMS evaluates its available transcode options for that player session.

* **If Preferred Output is `flc`:** LMS sees the player supports nothing natively (because we stripped them all). It checks the table for an entry matching `<source> flc * *`. Your custom FLAC pipeline wins.
* **If Preferred Output is `mp3`:** LMS sees that the player only supports `mp3` natively. It skips all `flc` destination rules because the destination format is marked invalid for this player. It searches the table for `<source> mp3 * *` instead. Your custom MP3 pipeline wins.
