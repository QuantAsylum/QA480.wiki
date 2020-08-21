**QA480 Operation and Use**
The QA480 is a precision oscillator that should deliver better than -140 dB (100 PPB) for THD, and better than -120 dB for THD+N. Most compelling about the QA480 are the following:

* USB Powered. While it's straightforward to find precision oscillators on ebay, these oscillators usually require a very low-noise supply to achieve their rated performance. The QA480 is powered from USB, requires about 330 mA, and is isolated from the USB power. 

* Integrated Attenuator. While it is interesting to have an oscillator with killer specs at a particular level, the utility is somewhat low as most equipment will require a level that differs from the output of the oscillator. The QA480 features 0 or +12 dBV of gain on the output, and up to 63 dB of attenuation, programmable in 1 dB steps.

* Programmable. The QA480 attenuator can be set by your application, facilitating automated measurements. The QA480 appears as a REST server with a simple interface. For example, to set the QA480 output to 4 dBV, you would issue the following HTTP PUT from your application:

```HTTP PUT http://localhost:9480/Settings/Level/4```

* Integrated notch. A well characterized notch is included to permit precise measurements on audio analyzers. 

**Front Panel**
The QA480 front panel is shown below:

![image](https://user-images.githubusercontent.com/27789827/90939536-d1204380-e3c0-11ea-9f3c-8d1d96f5054e.png)

The BNC connector on the left is the 1 kHz oscillator output. The nominal output (without gain or attenuation) is +6 dBV (+/- 0.5 dB). The best-case THD will likely be had at +4 dBV, and that THD level should be around -140 dB or better.

The *LINK* LED indicates the QA480 is communicating with the QA480 application running on the PC. The *Hi Gain Output* LED indicates the +12 dB output amplifier is active. This will be active anytime your output level is >6 dBV. 

The *Notch Bypass* LED indicates the notch is bypassed. Bypassing the notch is useful if you'd like to look at the spectrum without the influence of the notch without having to re-wire. 

**User Interface**
The QA480 user interface is shown below:
![image](https://user-images.githubusercontent.com/27789827/90939771-7dfac080-e3c1-11ea-9f04-506be978ff84.png)

In the UI, you may adjust the attenuator and/or gain. Both can be combined to deliver an output from +18 dBV to -57 dBV.

**Opening the QA480**
You might need to open your QA480 to make modifications. For example, you might want the oscillator and notch to target 2 kHz or 10 kHz. Or you might want to change the nominal output voltage. 

The lid can be removed from the QA480 by removing the top two hex screws on the front panel, and then removing the 6 flathead screws on the sides. There are 3 flatheads on the left side and 3 flatheads on the right side.

