## QA480 Operation and Use

The QA480 is a precision oscillator that should deliver better than -140 dB (100 PPB) for THD, and better than -120 dB for THD+N. Most compelling about the QA480 are the following:

* USB Powered. While it's straightforward to find precision oscillators on ebay, these oscillators usually require a very low-noise supply to achieve their rated performance. The QA480 is powered from USB, requires about 330 mA, and is isolated from the PC. 

* Integrated Attenuator. While it is interesting to have an oscillator with killer specs at a particular level, the utility is somewhat low as most equipment will require a level that differs from the output of the oscillator. The QA480 features 0 or +12 dBV of gain on the output, and up to 63 dB of attenuation, programmable in 1 dB steps. Combined, this gives an output range of +18 to -57 dBV. 

* Programmable. The QA480 attenuator output can be set by your application, facilitating automated measurements. The QA480 appears as a REST server with a simple interface. For example, to set the QA480 output to 4 dBV, you would issue the following HTTP PUT from your application:

```HTTP PUT http://localhost:9480/Settings/Level/4```

* Integrated notch. A well characterized notch is included to permit precise measurements on audio analyzers. 

* Size. The QA480 is 177mm wide, 97mm deep (116 mm including BNCs), and 44mm high. Combined with the QA401, you can easily carry a test setup in a backpack that will allow you to confirm operation of a DUT down to roughly -140 dB THD and -120 THD+N. 

## Schematics

The schematic for the QA480 oscillator section is located [HERE](https://github.com/QuantAsylum/QA480/files/5112603/Osc.pdf).

The schematic for the QA480 notch section is located [HERE](https://github.com/QuantAsylum/QA480/files/5112603/Osc.pdf).

The schematics are provided so that you can tune the oscillator and notch as needed. Generally, there shouldn't be a need to tune any further for 1 kHz operation. But if you want to re-target for another frequency, the schematics should make that possible. 

## Front Panel

The QA480 front panel is shown below:

![image](https://user-images.githubusercontent.com/27789827/90939536-d1204380-e3c0-11ea-9f3c-8d1d96f5054e.png)

The BNC connector on the left is the 1 kHz oscillator output. The nominal output (without gain or attenuation) is +6 dBV (+/- 0.5 dB). The best-case THD will likely be had at +4 dBV, and that THD level should be around -140 dB or better.

The *LINK* LED indicates the QA480 is communicating with the QA480 application running on the PC. The *Hi Gain Output* LED indicates the +12 dB output amplifier is active. This will be active anytime your output level is >6 dBV. 

The *Notch Bypass* LED indicates the notch is bypassed. Bypassing the notch is useful if you'd like to look at the spectrum without the influence of the notch without having to re-wire. 

## User Interface

The QA480 user interface is shown below:
![image](https://user-images.githubusercontent.com/27789827/90939771-7dfac080-e3c1-11ea-9f04-506be978ff84.png)

In the UI, you may adjust the attenuator and/or gain. Both can be combined to deliver an output from +18 dBV to -57 dBV.

You can find the setup program for the latest QA480 application at the link [here](https://github.com/QuantAsylum/QA480/releases).

## Opening the QA480

You might need to open your QA480 to make modifications. For example, you might want the oscillator and notch to target 2 kHz or 10 kHz. Or you might want to change the nominal output voltage. 

The lid can be removed from the QA480 by removing the top two hex screws on the front panel, and then removing the 6 flathead screws on the sides. There are 3 flatheads on the left side and 3 flatheads on the right side.

Be very careful when re-installing the screws. Make sure they are perpendicular to the case before turning, otherwise you might cross thread. Also, do not overtighten or you may strip the threads out. You should stop tightening once the screw has seated and you feel a slight resistance. If you do strip the threads, a dab of threadlocker can be used to keep the screw in place. 

## Factory Tuning

The QA480 requires some tuning at the factory. This tuning is done by changing resistors. The two resistors of interest are R33 and R43, and their location is shown in the picture below. Both are 0805 resistors.

![image](https://user-images.githubusercontent.com/27789827/90943153-78a37300-e3cd-11ea-962b-bbd5a139a6d4.png)

### R33

R33 sets the LED bias current. The LED is part of a photocoupler. On the input of the photocoupler is an LED, and on the output of the photocoupler is a CdS cell. By changing the LED current, you change the LED brightness and that changes the CdS cell resistance. The CdS resistance sets the loop gain. The loop gain needs to be exactly 1.0000000, otherwise the output will eventually die-out or saturate. The photocoupler is an [NSL-32SR2](https://www.digikey.com/product-detail/en/advanced-photonix/NSL-32SR2/NSL-32SR2-ND/5039808). As the LED current increases, the resistance of the CdS cell decreases.

The LED current can be checked by measuring the voltage on TP9. This voltage is the voltage across a resistor (412 ohms) that is in series with the LED. The target LED current is 5 mA, which gives 0.005*412 = 2.06V. The acceptable range is 4-6 mA, which means you want to see a voltage of 1.65V to 2.47V on this test point. The ground reference for the measurement can be the shell of a front-panel BNC connector.

IF you measure TP9 and the voltage is greater than 2.47V, you can bring it down by decreasing the value of R33. The value can be read from the resistor currently installed in R33. This value will typically be between 1 and 20 ohms. And a 9.1ohm resistor will be marked with "9R1". The sensitivity is fairly high here. For example, if you measure 3.3V with a 9.1 ohm resistor, then an 8.2 ohm will yield 2.13V. So, before changing this resistor make sure you have a range of resistors, roughly 0.5 to 1 ohm apart in value.

### R43

The output amplitude can be adjusted by changing R43. This resistor will have been changed to adjust the nominal output to 6.0 dBV, +/- 0.5 dB. When measuring output amplitude, you want to ensure you are using FlatTop windowing and a larger FFT size. The FlatTop window has minimum ripple and a wider bandwidth that will ensure the amplitude is accurate even if the frequency falls between two bins.

The as-built value for the R43 is 24.9K. The table below shows how the output will vary with different values for R43. The scaling is linear, so if your output is 10% low, then just increase the value of R43 by 10%. The value of R43 will have been adjusted by the factory to achieve the 6 dBV +/- 0.5 dB output window

![image](https://user-images.githubusercontent.com/27789827/90944106-c9b56600-e3d1-11ea-8ad7-d1347b7a89c7.png)

## Verifying Performance
The first step to verifying performance of the QA480 is to plug in the USB and let the QA480 warm up for a minute or two. When first turned on, the oscillator output will overshoot its target and could go to very high levels (+18 dBV). If that might be harmful to the DUT, then make sure you immediately adjust the QA480's output attenuator to minimize the output OR that you disconnect the DUT.

### Amplitude
After warmup, connect the QA480 1 kHz output to the QA401 L+ input, and short the L- input on the QA401 with a 50 or 75 ohm shorting block. Then, do the following:

1) In the QA401 application, issue File->Reset Startup Defaults to get to a known state
2) Select the +6 dBV input range
3) Select the FlatTop window function
4) In the QA480 application, press the Atten = 0 dB button to set a 6 dBV output.

At this point, verify the reported output of the QA480 is reported by the QA401 at 6 +/- 0.5 dB

### Frequency Drift

Keep the same settings as above, but increase the FFT size to 256K on the QA401. Select Visualizers->Wow and Flutter and select the 0.1 Hz/Div button setting. Allow a few cycles of updates to run with the setup undisturbed. The Wow and Flutter visualizer will plot the frequency over time for the QA480. 

![image](https://user-images.githubusercontent.com/27789827/90960581-6706ad80-e457-11ea-9deb-7506dabfa757.png)

Verify that the plot is showing a very stable frequency over the 5+ seconds of acquisition (256K FFT/48K sample rate yields = 5.33 seconds). Note the average frequency shown in the wow and flutter tool. You will need this in the step below.

## Notch Sweep
Keep the same settings as used above. Connect the L+ output of the QA401 to the Notch Input of the QA480.

1) Press the FreqResponse button on the QA401
2) Control+Click on the FreqResponse button to the open 

1) On the QA401