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

The schematic for the QA480 notch section is located [HERE](https://github.com/QuantAsylum/QA480/files/5133126/Notch.pdf).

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

In general, you do not need to open your QA480. It has been trimmed at the time of manufacture. But, you might want to open your QA480 to make modifications. For example, you might want the oscillator and notch to target 2 kHz or 10 kHz. Or you might want to change the nominal output voltage. 

The lid can be removed from the QA480 by removing the upper two hex screws on the front panel (there are 4 total, but only the two upper need to be removed), and then removing the 6 flathead screws on the sides (there are 3 flatheads on the left side and 3 flatheads on the right side).

Be very careful when re-installing the screws. Make sure they are perpendicular to the case before turning, otherwise you might cross thread. Also, do not overtighten or you may strip the threads. You should stop tightening once the screw has seated and you feel a slight resistance. If you do strip the threads, a dab of threadlocker can be used to keep the screw in place. 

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
2) Control+Click on the FreqResponse button and set the amplitude to -12 dBV
3) Inside that same dialog, set "Smoothing (octaves)" to "None"

Wait for a few cycles to run (remember, you should be at 256K FFT size). You should see a plot as below. This plot is a frequency sweep of the notch. 

![image](https://user-images.githubusercontent.com/27789827/90960753-b5687c00-e458-11ea-9d00-5e26515da99a.png)

After verifying the notch shape is as expected, stop the QA401 and select the File->Export Data->Export Notch User Weighting. Here, you need to enter the average frequency measured by the Wow and Flutter tool. Specify a meaningful file name, and then press "Export". You will see some key parameters of the notch. 

![image](https://user-images.githubusercontent.com/27789827/90960830-42133a00-e459-11ea-9da1-6ba5be6f8cbe.png)

Next, go back to the QA401 application, open the User Weighting context menu (control+click on the User weighting button) and specify the file you just exported:

![image](https://user-images.githubusercontent.com/27789827/90960878-9b7b6900-e459-11ea-878f-be6fa3782129.png)

Click OK and run the QA401 again. You should see a notch frequency response that appears as below. What is important here is that the amplitude at the center of the notch (1 kHz) is boosted to be 0 dB, as are the 2H, 3H, etc. In other words, what you see below is the notch response being de-warped to accurately show the fundamental and harmonics as if the notch weren't present.

![image](https://user-images.githubusercontent.com/27789827/90960905-ded5d780-e459-11ea-9789-a4f17f8e5378.png)

In the plot above, remember we have the L+ output of the QA401 routed to the Notch Input. Remove the L+ output from the QA401 and connect it to the Oscillator Output on the QA480. So, the signal chain now appears as QA480 Osc Output -> Notch Input and Notch Output -> QA401 L+ input.

Next, take the QA401 out of Frequency Response mode by pressing the RMS, THD and THD+N buttons (any of those 3 will do it, but we want to to show all 3 measurements). 

1. On the QA401 application, adjust the Y Max so the top of the graph is 30 dBV.
2. Control+click on the dBR button and press the "Set Display Peak to 0 dB". 

You should be looking at a plot similar to below. Note the THD is better than -140 dB and the THD+N is better than -120 dB.

![image](https://user-images.githubusercontent.com/27789827/90961052-f792bd00-e45a-11ea-87dc-7c6af0a70236.png)

### Automating Measurements

Beginning in release 1.917 of the QA401 application, there's now the ability to sweep the output from the QA480 programmatically using the plug-in shown below:

![image](https://user-images.githubusercontent.com/27789827/90981556-90d2d980-e516-11ea-9d53-993f34ddd587.png)

The options for the plug-in are shown below. In order to sweep the full range output of the QA480, you would specify -57 dBV to 18 dBV. You can check the box if you'd like to run THD+N, otherwise THD will run by default. 

![image](https://user-images.githubusercontent.com/27789827/90981578-ad6f1180-e516-11ea-9a5e-4b0cc0c5fc19.png)

Below, three runs for THD and THD+N are shown for unit MEE. The FFT was size 256K.

![image](https://user-images.githubusercontent.com/27789827/90981772-c75d2400-e517-11ea-80b9-5a8cb301021d.png)

![image](https://user-images.githubusercontent.com/27789827/90981781-d17f2280-e517-11ea-8b35-58bc67a64d2e.png)

There will be a slight difference for Hann versus Flattop window selection. The plot below shows a THD sweep with FlatTop (slightly worse) versus Hann. 

![image](https://user-images.githubusercontent.com/27789827/90981849-258a0700-e518-11ea-9a01-5689e4b0a165.png)

## Other Posts of Interest

Some other posts on the QA480 are linked below. These might be interesting if you are interested in learning about the evolution:

[Blog: Introducing the QA480](https://quantasylum.com/blogs/news/introducing-the-qa480)

[Forum: Introducing the QA480](https://forum.quantasylum.com/t/introducing-the-qa480/138)

[Forum: Oscillator + Notch RevD](https://forum.quantasylum.com/t/osc-notch-rev-d/85)

[Forum: Notch Filter Hardware RevC](https://forum.quantasylum.com/t/notch-filter-hardware-revc/60)

[
