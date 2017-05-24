# pier 0.14 wiki

## running from command line

syntax:
    pier [ fileIn fileOut ]

* fileIn: source image file with extension and path. existing 'fileIn.rec' from previous pier edit session is mandatory
* fileOut: tesseract ocr result will be stored in this file

images are saved as ".png" if possible, but other formats despite the extension are possible. 

## running without arguments

running pier without arguments starts a pier edit session. shell commands have suggestions / auto complete using the cmd module.
0.0.14 introduces doc string help with '? [ COMMAND ]'

## dependencies

pier depends on the pytesseract and PIL modules for python 3.x. tested on 3.6

## notes

### from "tesseract -h":

Page segmentation modes:
*  0    Orientation and script detection (OSD) only.
*  1    Automatic page segmentation with OSD.
*  2    Automatic page segmentation, but no OSD, or OCR.
*  3    Fully automatic page segmentation, but no OSD. (Default)
*  4    Assume a single column of text of variable sizes.
*  5    Assume a single uniform block of vertically aligned text.
*  6    Assume a single uniform block of text.
*  7    Treat the image as a single text line.
*  8    Treat the image as a single word.
*  9    Treat the image as a single word in a circle.
* 10    Treat the image as a single character.
* 11    Sparse text. Find as much text as possible in no particular order.
* 12    Sparse text with OSD.
* 13    Raw line. Treat the image as a single text line, bypassing hacks that are Tesseract-specific.

OCR Engine modes ( 3.05 ):
*  0    Original Tesseract only.
*  1    Cube only.
*  2    Tesseract + cube.
*  3    Default, based on what is available.

OCR Engine modes ( 4.00.00alpha ):
*  0    Original Tesseract only.
*  1    Neural nets LSTM only.
*  2    Tesseract + LSTM.
*  3    Default, based on what is available.

### from https://github.com/tesseract-ocr/tesseract/wiki/ :

"Disabling the dictionaries Tesseract uses should increase recognition if most of your text isn't dictionary words. They can be disabled by setting the both of the configuration variables load_system_dawg and load_freq_dawg to false."

Tesseract 	Leptonica 	Ubuntu
* 4.00 	1.74.0 	Must build from source
* 3.05 	1.74.0 	Must build from source
* 3.04 	1.71 	Ubuntu 16.04
* 3.03 	1.70 	Ubuntu 14.04
* 3.02 	1.69 	Ubuntu 12.04
* 3.01 	1.67 	

"Ensure that the development headers for Leptonica are installed before compiling Tesseract. Note that if building Leptonica from source, you may need to ensure that /usr/local/lib is in your library path. This is a standard Linux bug, and the information at [Stackoverflow](http://stackoverflow.com/questions/4743233/is-usr-local-lib-searched-for-shared-libraries) is very helpful."

"The neural network engine is selected by specifying OEM_LSTM_ONLY as the OcrEngineMode to TessBaseAPI::Init. (It will probably be made the default by release of 4.00.) From an API perspective, that is all that is required to use it. To recognize text from an image of a single text line, use SetPageSegMode(PSM_RAW_LINE). This can be used from the command-line with -psm 13

The neural network engine has not yet been integrated to enable the multi- language mode that worked with Tesseract 3.04, but this will be improved in a future release. Vertical text is also not yet supported, so support for Japanese and Traditional Chinese for example are limited to horizontally rendered text."

"Each version of Tesseract has its own language data you need to obtain. You must obtain and install trained data for English (eng) and osd. Verify that Tesseract knows about these two files (and other trained data you installed) with this command:
tesseract --list-langs."

"The Tesseract 4.00 neural network subsystem is heavily compute-intensive, using the order of ten times the CPU resources of the base Tesseract, but the impact is mitigated, if your platform supports it as follows:

* Open MP allows use of four cores in parallel if your machine has them.
* Intel/AMD processors that support SSE and/or AVX benefit from SIMD parallelization of the core matrix multiplications."

[UNLV Testing of Tesseract](https://github.com/tesseract-ocr/tesseract/wiki/UNLV-Testing-of-Tesseract)

[OpenCL](https://github.com/tesseract-ocr/tesseract/issues/837)

"There are multiple options for training:

* Fine tune. Starting with an existing trained language, train on your specific additional data. This may work for problems that are close to the existing training data, but different in some subtle way, like a particularly unusual font. May work with even a small amount of training data.
* Cut off the top layer (or some arbitrary number of layers) from the network and retrain a new top layer using the new data. If fine tuning doesn't work, this is most likely the next best option. Cutting off the top layer could still work for training a completely new language or script, if you start with the most similar looking script.
* Retrain from scratch. This is a daunting task, unless you have a very representative and sufficiently large training set for your problem. If not, you are likely to end up with an over-fitted network that does really well on the training data, but not on the actual data."

"3.0 version of box files can be converted for use with LSTM training by adding a tab character at end of each line. Mark EOL and Mark EOL Bulk functions under Edit in Box Editor tab of latest version of jTessBoxEditor - jTessBoxEditor-2.0-Beta can be used to do it automatically."
