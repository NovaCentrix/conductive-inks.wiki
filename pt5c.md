vim: set ft=markdown  wrap  tw=0  linebreak spell showbreak=|\   mouse=n:

---
title: MCU Test Board -- The Tarte-Py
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

* Part 5: Building a Test Bench
  - Testing concept (don't reinvent the wheel)
  - Raspberry Pi as main test computer
  - Writing test software in Python
  - Measuring with the Oscilloscope

* Part 6: Look at the Results
  - Unbox the PCB from the factory
  - Bring up the new PCB, make sure it works
  - Perform bit error tests
  - Analyze results
  - Look at DC Power supply signals

* Part 5c: MCU Test Board, The TARTE-PY

-->

![](images/to-be-determined.jpg)

Today we will go over the hardware design of the MCU board, which I've named Tarte-Py: Tester for Automatic Resistive Trace Experiments in Python. The board follows closely in concept to the `Pyboard` as noted in Part 4, but with some slight circuit changes and big mechanical changes to better fit our application.

## Pyboard Comparison, Features

![](images/pyboard-vs-tarte-compare.png)

I've tried not to stray too far from the Pyboard design. All the basic features are present and connected in the same manner to the microprocessor. Above is a comparison chart of the basic features. Differences of note are summarized in the sections below.

#### USB On-The-Go Capability

The Pyboard has unpopulated circuitry to support powering a USB device. I thought we might have some future applications for this, so I populated the circuit on the Tarte-Py board.

#### Real-Time Clock Battery

The Pyboard has pins where you can connect a RTC backup battery. This keeps the date and time even when the board is not powered up. Since there is so much space on this board, that I went ahead and just put the battery itself (a CR2032 coin cell).

#### Boot Button

This MCU has a pin which controls whether the user code or a factory boot-loader is executed at power-up. I added a push button for this boot pin. Based on my experience, this can be helpful and there was plenty of room on the board.

#### User Buttons

I added several more user buttons in addition to the one present on the Pyboard. There are four new buttons corresponding to each of the four LED colors, plus two general purpose extra buttons. The push-action button of the new rotary encoder knob corresponds to the existing Pyboard user button.

#### OLED Display and Rotary Encoder

Just for fun, I added a rotary encoder dial input and an OLED display. These are inexpensive, require very few additional pins, and open up the possibility of a stand-alone menu driven system in the software.

#### Magnetoresistive NVRAM

This is another "just for fun" addition. I was recently watching this [series on building a sub-$1000 cubesat](https://www.youtube.com/watch?v=m8TSiKHZbC8), and found that magnetoresistive MRAM chips are readily available and not wildly expensive. As someone who has used a computer with real hand-threaded core memory, I just couldn't resist the chance to play with this technology.

#### CAN Bus

I didn't bring out the CAN bus to a connector, because I stole those MCU pins to interface with the MRAM and the OLED. Also, I don't have any CAN widgets, and I didn't see that we could learn anything new from CAN that we couldn't learn from the other serial interfaces. That said, if we need to test the CAN bus interface later on, I can jumper those signals easily via test points.

#### Expansion

The Pyboard takes a clever approach implementing expansion modules. There are two groups of sixteen expansion pins are aligned along the edge of the board. These groups are labeled X and Y. Each group uses 8 pins from each side of the Pyboard. This way, a typical expansion module can be plugged into the Pyboard in either of two orientations, 180 degrees apart. For the Tarte-Py board, I decided a simple 8-bit port was sufficient for any expansions that we might need. 

#### Analog I/O

The Pyboard has connections for all the ADC and DAC pins of the MCU. I felt that just two analog signals would be enough for this application. Accordingly, the Tarte-Py has two analog inputs, and two outputs. The outputs may be either a DAC signal or a PWM.

## Pyboard Comparison, Mechanical

![](images/pyboard-and-case.jpg)

Damien George, the original author of Micropython and designer of the Pyboard, did a great job of cramming a lot of circuitry into a such a small package. My Tarte-Py version completely undoes all his hard work, exploding this compact 42 x 33 mm layout into a whopping 210 x 120 mm (an 18:1 increase). There was some method to my madness, however. Since I want to be able to insert the TraceR modules at many locations, I had to spread out the circuitry quite a bit. I also added copious test point for probing waveforms and voltages, and each test point takes up space as well. And since the board is already so big, why not put an OLED display, some buttons and a knob.

![](images/pyboard-vs-tarte-size.jpg)

This is the real PCB, without parts, which just arrived a few days ago. What's with the shape? Well, I really wanted to make it look like a big resistor symbol, but quickly realized that was too complicated. Instead, I took the shape of the TraceR module and scaled it up.

## TraceR Module Socket Locations

I was liberal in placing TraceR sockets on almost every signal imaginable. These fall into a few categories.

* Normal low-current signals used for I/O
* Higher current relay / LED drive signals
* Power supply traces

Because the TraceR modules incorporate a pair of traces in their design, the sockets are arranged in pairs as well. The power traces put both variable resistors of the TraceR module in parallel to lower the resistance and increase the current carrying ability.

## Why Are We Doing This Again?

You might reasonably wonder, why go to the effort of molding our project to mimic an existing project. Why not just make a unique board from scratch, with exactly those connections and devices needed and no more. The answer is two-fold. First of all, almost any MCU would be suitable for this trace resistance project -- its requirements are very flexible. Since I could make a suitable board in a dozen different ways, why not use the Pyboard as a starting point? The second reason is that we're not building upon just any open source project. Instead, we're building upon Micropython designer's reference board designed precisely for Micropython. Sure, I could make a custom designed board, tweak the Micropython parameters, and compile my own version of Micropython. But there is no reason to do this. With this selected approach I should be up and running in just minutes using the standard Pyboard build of Micropython (knock on wood).

## Build Logs and Notes

Those of you who are just interested in the experiments and bored by these electronic and software design details can now breathe a collective sigh of relief. From now on, I will be putting my detailed design and reference notes into a build log of each relevant repository. These will be in, or linked to from, the `readme.md` file so they will be easy to find. To date, the repositories for the designs are as follows:

* TraceR Module
  - [Software (Python)](https://github.com/NovaCentrix/chris-tracer-python)
  - [PCB (KiCad)](https://github.com/NovaCentrix/chris-tracer-pcb)

* Tarte-Py Module
  - [PCB (KiCad)](https://github.com/NovaCentrix/chris-tarte-py-pcb)
  - [Software (Python) COMING SOON](images/coming-soon.png)

* Test Control Computer
  - [Software (Python) COMING SOON](images/coming-soon.png)

## What's Next?

Now comes the really fun and exciting part of this project -- build the boards and begin testing. I'm going to be elbows-deep in solder paste and Python this week. If all goes as planned, the next article will show the assembly and initial bringing up of the Tarte-Py board. I plan to do the serial data test first, and see how much trace resistance the link can tolerate.

## About Me

I am the proprietor of Chris's Corner, an electrical engineer with more years in the field than I want to admit. I got hooked on electronics via Ham radio back in the 70s (WD4OLP / HL5ZJJ) and graduated from Georgia Tech in 1985. I've worked on all sorts of electronic projects, from government radars, NASA programs, industrial controllers, and consumer products. I've been here in South Korea for 20 years, where I've established a niche manufacturing company and an engineering consultancy. During pandemic I've sequestered myself here in my home office and laboratory, keeping busy on engineering projects and writing technical articles in my free time.

![](images/chris-mugshot-240.jpg)

