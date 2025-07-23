SqueezeDSP now uses Sox Resampling as I found the secret sauce that unlocks the highest quality conversions, the notes below relate to bog-standard sox

`func (myResampler *Resampler) ReadnResampleFile2Buffer(filePath string) ([][]float64, error) {
	functionName := "ReadnResampleFile2Buffer"
	mySampleRate := strconv.Itoa(myResampler.ToSampleRate)
	//cmd := exec.Command(myResampler.SOXPath, filePath, "-r", mySampleRate, "-t", "wav", "-q", "-")
	args := []string{
		filePath,
		"-b", "32",
		"-e", "float",
		"-t", "wav", // Explicitly set output format to WAV
		"-", // Output to stdout
		"rate", "-v", "-s", mySampleRate,
	}

	cmd := exec.Command(myResampler.SOXPath, args...)

	// Create a bytes.Buffer to capture the output
	var out bytes.Buffer
	cmd.Stdout = &out

	// Run the command
	err := cmd.Run()
	if err != nil {
		ErrorText := packageName + ":" + functionName + " Error running sox command: " + err.Error()
		return nil, errors.New(ErrorText)
	}
	// The output is now in the 'out' buffer.
	// You can convert it to a bytes.Reader with bytes.NewReader()
	myReader := bytes.NewReader(out.Bytes())
	var myDecoder foxWavReader.WavReader

	myDecoder.Input = myReader

	err = myDecoder.DecodeWavHeader()
	if err != nil {
		panic(err)
	}

	var WG sync.WaitGroup
	DecodedSamplesChannel := make(chan [][]float64, 2)
	WG.Add(1)
	go func() {
		defer func() {
			close(DecodedSamplesChannel)
			WG.Done()
		}()
		myDecoder.DecodeInput(DecodedSamplesChannel)

	}()

	mySamples := make([][]float64, myDecoder.NumChannels)
	WG.Add(1)
	go func() {

		defer func() {
			WG.Done()
		}()
		var ResultCounter int

		for decodedResult := range DecodedSamplesChannel {
			// Discard decoded results
			for i := int(0); i < len(decodedResult); i++ {
				mySamples[i] = append(mySamples[i], decodedResult[i]...)
			}

			ResultCounter += len(decodedResult[0])

		}
	}()

	WG.Wait()
	myResampler.debug("ReadnResampleFile2Buffer: " + strconv.Itoa(len(mySamples[0])) + " samples read")

	return mySamples, nil
}`

SqueezeDSP has a built in resampler which is used for matching the sample rate of the supplied FIR filter wav file to that of the incoming stream. The filter is resampled and then Normalized. I have attempted to tune these settings as the output is not always predictable based on the input.

The results show that it is better to downsample a FIR filter than upsample it. The expected impulse is shown in yellow, where a SoX conversion has been run this is in white


![Test_Filter](https://github.com/user-attachments/assets/57d00063-f075-497d-be9a-248d5b2a64b2)

![Cavern4iLouds](https://github.com/user-attachments/assets/31240acc-c21c-4768-873c-eb5d179f3922)

![iLoud_Difficult](https://github.com/user-attachments/assets/d1940380-2de3-495a-801c-4734b34dd628)

You can see from the above that down-sampling is best. That the impulse volume may vary depending upon the sampling rate, and that best case upsampling introduces a roll-off in the upper frequencies.

