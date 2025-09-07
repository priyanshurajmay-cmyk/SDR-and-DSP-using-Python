# 1.SDR-and-DSP-using-Python
## Software-Defined Radio (SDR)
Software Defined Radio (SDR) is a radio communication system where components that are traditionally implemented in hardware (like mixers, filters, amplifiers, and modulators) are instead implemented by means of software on a personal computer or embedded system. This provides a tremendous amount of flexibility, as the radio's functionality can be changed by simply modifying the software.

## Digital Signal Processing (DSP)
Digital Signal Processing (DSP) is the method of using computers and other digital hardware to analyze, modify, and extract information from real-world signals like sound, images, and radio waves. In essence, it's about translating analog signals into a digital format (numbers) and then using mathematical techniques to manipulate those numbers for a specific purpose.

Technology Used: All code examples are provided in Python, utilizing the powerful NumPy library for math functions and Matplotlib for visualizing signals and data. The text notes that despite Python's general speed, these libraries are highly optimized as they are implemented in C/C++.

# 2. Frequency Domain
Frequency Domain, a crucial concept in Digital Signal Processing (DSP) and wireless communications.

The main idea is that viewing a signal in the frequency domain can reveal important features that are hidden in its natural state, the Time Domain. The text illustrates this with an example where two signals look like random noise in the time domain but show clear, distinct structures when converted to the frequency domain.

Essentially, the frequency domain breaks down a signal into its constituent frequencies (like separating the bass, mid, and treble in a song), making it much easier to analyze and manipulate. The chapter will cover the methods for this conversion, such as the Fourier transform.
## Fourier Series
The basics of the frequency domain start with understanding that any signal can be represented by sine waves summed together. When we break a signal down into its composite sine waves, we call it a Fourier series. Here is an example of a signal that is made up of only two sine waves:

![](https://pysdr.org/_images/summing_sinusoids.svg)

To understand how we can break down a signal into sine waves, or sinusoids, we need to first review the three attributes of a sine wave:
1. Amplitude
2. Frequency
3. Phase

Amplitude: This is the strength or intensity of the wave. Think of it as the volume of a sound—a taller wave means a louder, stronger signal.

Frequency: This is the speed of the wave, measured by how many full cycles happen in one second. A high-frequency wave wiggles very fast (like a high-pitched sound), while a low-frequency wave wiggles slowly (like a low-pitched bass sound).

Period: This is the time it takes for the wave to complete one full cycle from start to finish. It's the inverse of frequency; a high-frequency (fast) wave has a very short period.

Phase: This is the starting position of the wave. It describes how much the wave is shifted forward or backward in time. The only real difference between a sine wave and a cosine wave is their phase.

![](https://pysdr.org/_images/amplitude_phase_period.svg)

## Time-Frequency Pairs
A sine wave, with frequency f, looks like in the time and frequency domain:
![](https://pysdr.org/_images/sine-wave.png)

The time domain is an oscillating function. The signal has a single frequency, which is why we see a single spike/peak in the frequency domain. The mathematical name for a spike like this is called an “impulse”.

## Fourier Transform
Mathematically, the “transform” we use to go from the time domain to the frequency domain and back is called the Fourier Transform.

## Time-Frequency Properties
1. Linearity Property
2. Frequency Shift Property
3. Scaling in Time Property
4. Convolution in Time Property
5. Convolution in Frequency Property

## Fast Fourier Transform (FFT)
The FFT is a function with one input and one output. It converts a signal from time to frequency:

![](https://pysdr.org/_images/fft-block-diagram.svg) ![](https://pysdr.org/_images/fft-io.svg)

## Negative Frequencies
There isn’t really such thing as a “negative frequency” when it comes to transmitting/receiving RF signals, it’s just a representation we use.

# 3. IQ Sampling
IQ sampling, a.k.a. complex sampling or quadrature sampling.
IQ sampling is the form of sampling that an SDR performs, as well as many digital receivers (and transmitters).
1. Nyquist Sampling
2. Quadrature Sampling

## Complex Numbers
![](https://pysdr.org/_images/complex_plane_1.png)

A complex number is really just two numbers together, a real and an imaginary portion. A complex number also has a magnitude and phase, which makes more sense if you think about it as a vector instead of a point. Magnitude is the length of the line between the origin and the point (i.e., length of the vector), while phase is the angle between the vector and 0 degrees, which we define as the positive real axis:

![](https://pysdr.org/_images/complex_plane_2.png)

## Complex Numbers in FFTs
The output of an FFT is an array of complex numbers, and each complex number gives you the magnitude and phase, and the index of that number gives you the frequency. If you generate sinusoids at those frequencies/magnitudes/phases and sum them together, you’ll get your original time domain signal (or something very close to it, and that’s where the Nyquist sampling theorem comes into play).

## Receiver Side
![](https://pysdr.org/_images/IQ_diagram_rx.png)

## Receiver Architectures

![](https://pysdr.org/_images/receiver_arch_diagram.svg)


# 4. Digital Modulation
The main goal of modulation is to squeeze as much data into the least amount of spectrum possible. Technically speaking we want to maximize “spectral efficiency” in units bits/sec/Hz. Transmitting 1’s and 0’s faster will increase the bandwidth of our signal (recall Fourier properties), which means more spectrum is used. 

![](https://pysdr.org/_images/am_fm_animation.gif)

## Differential Coding
Because the output is based on the previous step’s output, we must start the output with an arbitrary 1 or 0, and as we’ll show during the decoding process, it doesn’t matter which one we choose (we must still transmit this starter symbol!).

# 5. PlutoSDR in Python

The PlutoSDR (a.k.a. ADALM-PLUTO) is a low-cost SDR (just over $200) that is capable of transmitting and receiving signals from 70 MHz to 6 GHz. It is a great SDR for those who have outgrown the $20 RTL-SDR. The Pluto uses a USB 2.0 interface, which limits the sample rate to around 5 MHz if you want to receive 100% of samples over time. That being said, it can sample up to 61 MHz and you can capture contiguous bursts up to around 10M samples long at a time, allowing the Pluto to capture an enormous amount of spectrum at once. It is technically a 2x2 devices, but the second transmit and receive channels are only accessible through U.FL connectors inside the case, and they share the same oscillators so you can’t receive on two different frequencies at once. Below shows the block diagram of the Pluto, as well as the AD936x which is the RF integrated circuit (RFIC) inside the Pluto.


![](https://pysdr.org/_images/ad9361.svg)

# 6. USRP in Python
 the UHD Python API to control and receive/transmit signals with a USRP which is a series of SDRs made by Ettus Research (now part of NI). We will discuss transmitting and receiving on the USRP in Python, and dive into USRP-specific topics including stream arguments, subdevices, channels, 10 MHz and PPS synchronization.

 ![](https://pysdr.org/_images/usrp.png)

 # 7. BladeRF in Python
 The bladeRF 2.0 (a.k.a. bladeRF 2.0 micro) from the company Nuand is a USB 3.0-based SDR with two receive channels, two transmit channels, a tunable range of 47 MHz to 6 GHz, and the ability to sample up to 61 MHz or as high as 122 MHz when hacked. It uses the AD9361 RF integrated circuit (RFIC) just like the USRP B210 and PlutoSDR, so RF performance will be similar. The bladeRF 2.0 was released in 2021, maintains a small form factor at 2.5” x 4.5”, and comes in two different FPGA sizes (xA4 and xA9). While this chapter focuses on the bladeRF 2.0, a lot of the code will also apply to the original bladeRF which came out in 2013.

 ![](https://pysdr.org/_images/bladeRF_micro.png)

 ## bladeRF Architecture
 ![](https://pysdr.org/_images/bladeRF-2.0-micro-Block-Diagram-4.png)

 ## Oscillators, PLLs, and Calibration
 All direct-conversion SDRs (including all AD9361-based SDRs like the USRP B2X0, Analog Devices Pluto, and bladeRF) rely on a single oscillator to provide a stable clock for the RF transceiver. Any offsets or jitter in the frequency produced by this oscillator will translate to frequency offset and frequency jitter in the received or transmitted signal. This oscillator is onboard, but can optionally be “disciplined” using a separate square or sine wave fed into the bladeRF through a U.FL connector on the board.

 ![](https://pysdr.org/_images/bladeRF-2.0-micro-Block-Diagram-4-oscillator.png)

 # 8. RTL-SDR in Python
 The RTL-SDR is by far the cheapest SDR, at around $30, and a great SDR to start with. While it is receive-only and can only tune up to ~1.75 GHz, there are numerous applications it can be used for. In this chapter, we learn how to set up the RTL-SDR software and use its Python API.
![](https://pysdr.org/_images/rtlsdrs.svg)

 ## RTL-SDR Background
 The RTL-SDR came into existence around 2010 when folks discovered they could hack low-cost DVB-T dongles that contained the Realtek RTL2832U chip. DVB-T is a digital television standard primarily used in Europe, but what was interesting about the RTL2832U was that the raw IQ samples could be directly accessed, allowing the chip to be used to build a general purpose receive-only SDR.

The RTL2832U chip includes the analog-to-digital converter (ADC) and USB controller, but it must be paired with an RF tuner. Popular tuner chips include the Rafael Micro R820T, R828D, and Elonics E4000. The tunable frequency range is based on the tuner chip and is usually around 50 - 1700 MHz. The maximum sample rate, on the other hand, is determined by the RTL2832U and your computer’s USB bus, and is usually around 2.4 MHz without dropping too many samples. Keep in mind that these tuners are extremely low-cost and have very poor RF sensitivity, so adding a low-noise amplifier (LNA) and bandpass filter is often necessary to receive weak signals.

The RTL2832U always uses 8-bit samples, so the host machine will receive two bytes per IQ sample. Premium RTL-SDRs usually come with a temperature-controlled oscillator (a.k.a. TCXO) in place of the cheaper crystal oscillator, which provides better frequency stability. Another optional feature is a bias tee (a.k.a. bias-T), which is an onboard circuit that provides ~4.5V DC on the SMA connector, used to conveniently power an external LNA or other RF components. This extra DC offset is on the RF side of the SDR so it does not interfere with the basic receiving operation.

# 10. Noise and dB
Concepts include AWGN, complex noise, and SNR/SINR. We will also introduce decibels (dB) along the way, as it is widely within wireless communications and SDR.

## Decibels (dB)
Working in dB is extremely useful when we need to deal with small numbers and big numbers at the same time, or just a bunch of really big numbers. Consider how cumbersome it would be to work with numbers of the scale in Example 1 and Example 2.

Example 1: Signal 1 is received at 2 watts and the noise floor is at 0.0000002 watts.

Example 2: A garbage disposal is 100,000 times louder than a quiet rural area, and a chain saw is 10,000 times louder than a garbage disposal (in terms of power of sound waves).

Without dB, meaning working in normal “linear” terms, we need to use a lot of 0’s to represent the values in Examples 1 and 2. Frankly, if we were to plot something like Signal 1 over time, we wouldn’t even see the noise floor. If the scale of the y-axis went from 0 to 3 watts, for example, the noise would be too small to show up in the plot. To represent these scales simultaneously, we work in a log-scale.

![](https://pysdr.org/_images/linear_vs_log.png)

# 11. Filter Basics
Filters are used in many disciplines. For example, image processing makes heavy use of 2D filters, where the input and output are images. You might use a filter every morning to make your coffee, which filters out solids from liquid. In DSP, filters are primarily used for:

Separation of signals that have been combined (e.g., extracting the signal you want)
Removal of excess noise after receiving a signal
Restoration of signals that have been distorted in some way (e.g., an audio equalizer is a filter)
There are certainly other uses for filters, but this chapter is meant to introduce the concept rather than explain all the ways filtering can happen.

![](https://pysdr.org/_images/analog_digital_filter.png)
![](https://pysdr.org/_images/filter_types.png)

![](https://pysdr.org/_images/rect_fat_rect_conv.gif)

# 13. Channel Coding

The purpose of channel coding is to detect and correct errors at the receiver. If we allow some room for error, then we can transmit at a higher order modulation scheme, for example, without having a broken link. As a visual example, consider the following constellations showing QPSK (left) and 16QAM (right) under the same amount of noise. QPSK provides 2 bits per symbol, while 16QAM is twice the data rate at 4 bits per symbol. But note how in the QPSK constellation that the symbols tend to not pass the symbol decision boundary, or the x-axis and y-axis, which means the symbols will be received correctly. Meanwhile in the 16QAM plot, there is overlap in the clusters, and, as a result, there will be many incorrectly received symbols.
![](https://pysdr.org/_images/qpsk_vs_16qam.png)
![](https://pysdr.org/_images/tx_rx_chain.svg)

# 15. Multipath Fading
All realistic wireless channels include many “reflectors”, given that RF signals bounce. Any object between or near the transmitter (Tx) or receiver (Rx) can cause additional paths the signal travels along. Each path experiences a different phase shift (delay) and attenuation (amplitude scaling). At the receiver, all of the paths add up. They can add up constructively, destructively, or a mix of both. We call this concept of multiple signal paths “multipath”. There is the Line-of-Sight (LOS) path, and then all other paths. In the example below, we show the LOS path and a single non-LOS path:
![](https://pysdr.org/_images/multipath.svg)

What tends to happen is we get a mix of constructive and destructive interference, and it changes over time as the Rx, Tx, or environment is moving/changing. We use the term “fading” when referring to the effects of a multipath channel changing over time. That’s why we often refer to it as “multipath fading”; it’s really the combination of constructive/destructive interference and a changing environment. What we end up with is a SNR that varies over time; changes are usually on the order of milliseconds to microseconds, depending on how fast the Tx/Rx is moving. Beneath is a plot of SNR over time in milliseconds that demonstrates multipath fading.

![](https://pysdr.org/_images/multipath_fading.png)


# 17. Synchronization
Channel coding can be used to deal with noisy channels, such as when you have low SNR at the receiver. Filtering out as much as possible before digitally processing the signal always helps. In this chapter we will investigate how synchronization is performed on the receiving end. Synchronization is a set of processing that occurs before demodulation and channel decoding. The overall tx-channel-rx chain is shown below, with the blocks discussed in this chapter highlighted in yellow. (This diagram is not all-encompassing–most systems also include equalization and multiplexing).
![](https://pysdr.org/_images/sync-diagram.svg)
![](https://pysdr.org/_images/costas_animation.gif)\

## Frame Synchronization
At the receiver we need to be able to identify when a new frame begins. Customarily the frame header (at the MAC layer) contains how many bytes are in the frame. We can use that information to know how long the frame is, e.g., in units samples or symbols. Nonetheless, detecting the start of frame is a whole separate task. Below shows an example WiFi frame structure. Note how the very first thing transmitted is a PHY-layer header, and the first half of that header is a “preamble”. This preamble contains a synchronization sequence that the receiver uses to detect start of frames, and it is a sequence known by the receiver beforehand.

![](https://pysdr.org/_images/wifi-frame.png)
