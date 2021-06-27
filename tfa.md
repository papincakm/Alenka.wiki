# Time-Frequency analysis (TFA)

Computes the short-time Fourier transform of samples of the selected channel and visualizes it in a form of a spectrogram. The TFA tracks the position indicator in the main window.

## How to Use
1. Open a sample file.
2. Select the time in the upper toolbar: Window -> Time-frequency analysis.
3. Configure the desired values in the toolbar.
4. Unfreeze the window

## Toolbar options
* select channel
* select time
* set frame size - the number of samples in a single FFT inside of the STFT.
* set hop size - the number of samples by which the window is slid between each FFT
* set minimum frequency to display
* set maximum frequency to display
* select filtration window applied to single-window samples pre FFT
* select 1/f compensation - divides each pixel in the spectrogram by its frequency
* select log compensation - logarithms each pixel
* Control the gradient with left-mouse click + drag, reset with middle-mouse button