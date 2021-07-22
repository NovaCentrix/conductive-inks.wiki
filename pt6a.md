vim: set ft=markdown  wrap  tw=0  linebreak spell showbreak=|\   mouse=n:

---
title: TARTE-PY Assembly and First Test
documentclass: extarticle
colorlinks: true
urlcolor: blue
geometry: margin=1cm
papersize: a4
fontsize: 14pt
text-align: left
hyphenate: false
header-includes:
- \usepackage[document]{ragged2e}
- \lefthyphenmin=64
- \pagenumbering{gobble}

---

<!---
symOmega = '\u03A9'
symMu = '\u03BC'
symDot = '\u00B7'

* Part 6: Look at the Results
  - Unbox the PCB from the factory
  - Bring up the new PCB, make sure it works
  - Perform bit error tests
  - Analyze results
  - Look at DC Power supply signals
-->

![](images/part6-lead-image-maybe.jpg)

The Tarte-Py boards have arrived, been assembled, and tested. In fact, one of them is running a series of tests right now as I type this post. How did it go? In summary, this was one of the worse board bring-ups I've experienced in recent memory. Fortunately, the problems were eventually solved and the boards are now working.

## Problems Galore

The blank PCBs arrived as expected and had no observable issues. As I mentioned earlier, I decided to reflow these board myself in my lab -- a first for The Stumbler. The process of using the stencil to apply solder paste went quite well. I hand placed parts on two boards instead of just one, reasoning that as a beginner I might fry a board on my first attempt. The first sign of trouble was when the solder paste began to dry out during parts placement. Despite this, oven reflow appeared to go well, although some parts near the edges weren't soldered correctly. In hindsight, there were many more bad connections than I realized upon first inspection and touch-up. You can imagine the troubleshooting headaches that ensued.

![Tarte-Py fresh from the oven](images/tarte-py-fresh-from-the-oven.jpg)

I will be documenting more details in the build logs, but I'll share two memorable bugs here. In the ninth-inning of debugging the board, I could not make the USB DFU bootloader work no matter what I tried. Everything seemed correct, and I had two other STM32F405 evaluation boards on hand to compare signals. Finally I realized the issue was the crystal oscillator. Adjusting load capacitors on the crystal of an MCU oscillator is standard practice. You often have to tweak these capacitors to ensure the oscillator starts. My oscillator was running just fine. The culprit turned out to be the start-up time. All of the other bootloader interface ports of this MCU rely on internal RC oscillator, not the crystal. But the DFU bootloader, because it uses USB, requires a crystal oscillator. Furthermore, it turns out that the oscillator must be up and running within a certain undocumented time limit. Once I figured that out, it was just a matter of changing the crystal shunt capacitors to make my oscillator stabilize more quickly.

![One of these pins is not like the other](images/tarte-usb-micro-hidden-damage-exposed.jpg)

The final bug I solved was the micro USB connector. I suspected an issue with the connector, but I just couldn't find the problem. I resoldered it a couple of times, and even built up the same USB circuit on the partially-completed second board and had no problems. There was something wrong with this USB connector that I couldn't find. And then I happened peek inside the mating portion of the connector -- one of the pins was coated with crud, no doubt caused by my overzealous resoldering attempts. It was really hard to find, because the connections would partially work. And when you checked for continuity with an ohm meter, or measured voltages with a volt meter, everything looked normal. Once the connector was replaced, it only took a few minutes to install Micropython. I was so happy to see this welcome message:

![Tarte-Py Welcome Message First Boot](images/tarte-py-welcome-screen.jpg)



## Calibrating the TraceR Modules

![TraceR Module Calibration and Text Jig](images/tracer-calibration-jig.jpg)

In parallel with the Tarte-Py circuit board debugging, I was also calibrating the TraceR modules. I made a simple test jig to easily measure the resistance by my Keithley 195A bench top digital multimeter. In a nutshell, this involved a Python script running on the test computer which would sweep through all wiper settings on the Digipot and record the actual measured resistance on the DMM. All the data so collected was processed to generate Digipot wiper registers for each integer ohmic value between the wiper extremes -- this varied a little with each Digipot, but was typically from 12 to 270 ohms.

![Measured Resistance vs Digipot Wiper Settings](images/tracer-calibration-plot-sample.png)

The plotted results are summarized below. And while it could probably be improved upon, the error falls around 0.15 ohms across the span of values and seems more than adequate for this project. 

![Final Calibrated Error, Commanded vs Measured Ohms](images/tracer-check-plot-sn3.png)

## First Test

Ultimately one Tarte-Py was completely ready for testing, and second one is working but partially assembled (jumper pins and test points not installed). The Pyboard firmware was installed and it booted into Micropython right away. The first test I wanted to try is to see how increased trace resistance impacts asynchronous serial data communications. The test computer should send a packet of data to the Tarte-Py, which simply echoes it back. Repeated this many times and keep track of any errors as you increase the simulated trace resistance. 

![BURN.BABY.BURN Routine from Apollo 11 Lunar Lander](
images/luminary-pg748-burn-baby-burn.jpg)

One could use random data for these test packets, but that's boring. I decided a more interesting corpus would be the 65,614 lines of source code from Luminary 99, the control program used by the Apollo 11 Lunar Module back in 1969 (note x). Each line of source code is transmitted as a packet to which a 32-bit CRC is affixed. The echoed packet is checked and any errors are tabulated and logged. For any given simulated trace resistance, the test program cycles through the complete source code four times. I picked four cycles to give about an hour per run. This series of tests are done at 115200 baud with a pacing gap of five milliseconds between each transaction. At this rate, one cycle through the source code takes about 15 minutes, so four cycles is about one hour. Six such runs were performed at 75 ohm steps as follows:

  * Shunt (no TraceR, shorting jumpers used instead)
  * R=11 (minimum TraceR resistance)
  * R=75
  * R=150
  * R=225
  * R=270 (maximum TraceR resistance)
  
The following figure shows the tabulated results from these runs:

![](images/collate_plot.png)

## This is a Surprise

At this baud rate, and based on our previous estimates back in part two of this series, I wasn't expecting the trace resistance to have much effect. But I'm doubly surprised at these results. First of all, these error rates seem too high for two microprocessors sitting on the same lab bench and communicating over tens of centimeters of wires. I wouldn't expect to find any error in only one hour of data transmissions under these circumstances. I guess this is either the Raspberry Pi OS preempting my test program, or cross-talk / interference from the cabling or breadboard fixture. And while you might convince me that the TraceR module with its Digipots is the culprit, these errors are showing up with the TraceR is completely removed from the circuit and bypassed with shorting jumpers. 

Secondly, the error decreases with increased trace resistance. This isn't as crazy it seems at first glance, and may be the clue as to the unexpectedly high error rates. As we reviewed in part three, one thing increased trace resistance will do is to slow down the rise and fall times due to the input gate capacitance of ICs. If you are running at high speeds, this is an unwanted effect. The data speeds of this test are comparatively slow, but the edge transition times are the key factor. A square wave of only 1 Hz might be considered a "high speed" signal if the rise times are very fast -- a 1PPS timing reference generated from the precise tracking oscillator inside a GPS receiver is one such example. 

If there is unexpected noise or cross talk on the serial lines, increasing the trace resistance slows down the edge times, and this can reduce the unintentional radiated emissions and interference. In fact, this is a common technique used to slow down signal transitions to pass RF emissions tests. I/O pin transition times can even be programmed on some ICs for this exact reason. I will be exploring this issue and will report my findings in a later post.

## Speaking of Edge Times

Just out of curiosity, I did a quick-and-dirty test of edge times vs simulated trace resistance. Stepped the TraceR from one extreme to the other while data was being exchanged, and did an oscilloscope screen capture at each value along the way. Packing these into a short video clip, you can dynamically see the rise and fall times slowing down as the resistance is turned up.

![Edge times vs TraceR resistance](images/rsweep-edge-times.mp4)

## What's Next?

I will try to unravel the serial port error rate mystery next post, and also do some DC power trace tests. Also look for some more tests on edge times and higher frequency signal testing. If you have any particular tests you'd like me to explore, please reply in the comments below.

## About Me

I am the proprietor of Chris's Corner, an electrical engineer with more years in the field than I want to admit. I got hooked on electronics via Ham radio back in the 70s (WD4OLP / HL5ZJJ) and graduated from Georgia Tech in 1985. I've worked on all sorts of electronic projects, from government radars, NASA programs, industrial controllers, and consumer products. I've been here in South Korea for 20 years, where I've established a niche manufacturing company and an engineering consultancy. During pandemic I've sequestered myself here in my home office and laboratory, keeping busy on engineering projects and writing technical articles in my free time.

![](images/chris-mugshot-240.jpg)

## Notes

Luminary 99 

