vim: set ft=markdown  wrap  tw=0  linebreak spell showbreak=|\   mouse=n:

---
title: Using Printed Inks as Heaters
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

![](images/to-be-determined.jpg)

# Flexible Heater Sheets

Not all applications of conductive inks utilize electronic circuits with micro controllers and ICs. Some applications use resistive inks printed in various patterns on flexible substrates used as a simple heating element. Here is an example I found just searching on Amazon (see note 1):

![](images/printed-heating-sheet-amazon.jpg)

I thought I would take a look at these heaters, and see if I could make an algorithm to automatically design these heater traces given a set of user constraints. If successful, I could write a Heater Calculator in Python or C++, for example. But first, I need to understand the issues involved. Let's start with the inks.

## Carbon-based Printable Inks

The inks which I exampled in Part 1 of the Conductive Inks series were designed to be as conductive as possible, to mimic a conductor. But you can get Carbon-based inks as well. These inks are meant to be used as resistors, and hence they have a higher resistivity. I considered the three standard Carbon-based inks listed in the Novacentrix store, and compared their properties to the other inks we looked at before. These are available for both screening and inkjet printing processes.

![Sheet Resistances, Including Carbon-based Inks](images/sheet-resistance-carbon.png)

Next, I added Carbon-based inks to the plot of trace resistance for a 100 mil (2.54 mm) wide trace that is 2 inches long (an example power trace we looked at before), and also one that was 100 mm wide.

![](images/trace-resistance-100mil.png)

![](images/trace-resistance-394mil.png)

Next, I plotted resistance of a 2-inch length of Carbon-based ink trace versus its width, varying it from 1 to 100 mm. 

![](images/trace-resistance-vs-widths.png)

As you can see, we can make some appreciable resistances with these inks, which is exactly what we need for a heater. 

## Trace Routing Topologies

On the example heater above, you'll notice that the PCB trace takes a winding path over the heating sheet surface. If you search around the internet, you'll notice these heater traces are routed in all kinds various patterns. Let's start with some basic patterns and see if we can see any trend.

#### Two-Bars

Starting off, imagine this fictional PCB which is covered with one big 100 mm square of a resistive material. It is connected to a source of power by strips of ideal copper along each edge. Let's call this topology 2-Bars.

![One Big Square](images/sheets-merge-0xxa.png)

The total resistance of this arrangement depends on the material, of course, but let's normalize that away and simply say the resistance of this heater is 1R ohms.

![](images/sheets-merge-0xxb.png)

Next, consider some variations on this theme, all of them referenced to the same 100 mm square region, and using the same exact resistive material. In Figure 002, I split the square down the middle with an infinitely thin X-Acto knife. This now doubles the resistance of each patch of material to 2R, but since they are connected in parallel, the total resistance doesn't change -- it's still 1R.

In Figures 003 and 004, I've made the patches thinner. But despite having different shapes, you'll notice the end result is the same. When coverage of the 100 mm square is 50%, the resistance you will get from this topology is 2R -- double the original value.

Note: regarding Figure 004 and others to follow. I didn't have enough space on my little sign to write "8R || 8R || 8R || 8R", so I made up my own shorthand and wrote "8R || (4x)" instead.

![](images/sheets-merge-0xxc.png)

In Figure 005, the trend continues and I've left only two 12.5 mm wide strips. This is a region coverage 25%, and the resistance is 4R. I'm going to tentatively conclude that for this topology, the resistance is simply the 1R resistance of a 100% region divided by the fractional coverage of the same region. 

#### Three-Bars

![](images/sheets-merge-1xxa.png)

Next, consider this 3-Bar topology shown in Figure 101. I've added a bar down the middle, and connected the outer bars. This arrangement results in a total resistance of R/4 when the 100 mm region is completely filled in like this.

![](images/sheets-merge-1xxb.png)
![](images/sheets-merge-1xxc.png)

In Figures 102, 103, and 104, I've thinned down the traces like before, and observed that the resistance follows the same pattern as before. 

#### Five-Bars

![](images/sheets-merge-2xxa.png)

Finally I made a topology I'm calling 5-Bars, with five interleaving fingers as shown in Figure 201. In this topology, the resistance of the 100% covered region is R/16.

![](images/sheets-merge-2xxb.png)
![](images/sheets-merge-2xxc.png)

The same trend can be observed here, as well.

## Conclusion

Let Rmax be the maximum resistance of a region which is 100% filled with resistive material. Then the resistance of any particular heater will be a function of the fractional regional coverage of the interconnecting fingers:

```
  Rheater = Rmax / Fcoverage

  where:   Rmax = 1R    2-Bar topology
           Rmax = R/4   3-Bar topology
           Rmax = R/16  5-Bar topology
```

As we explore more heater designs, we'll see if this rule holds true, or needs to be adjusted. Note that I haven't yet considered the serpentine routing method of the example heater shown in the introduction. I also will point out that for now, I'm ignoring the resistance of the copper bars connecting our power source to the resistive heating elements. That will eventually need to be considered, but first let's get a good understanding of the different topologies and when to use them. That is something we will explore in the next article.

## About Me

I am the proprietor of Chris's Corner, an electrical engineer with more years in the field than I want to admit. I got hooked on electronics via Ham radio back in the 70s (WD4OLP / HL5ZJJ) and graduated from Georgia Tech in 1985. I've worked on all sorts of electronic projects, from government radars, NASA programs, industrial controllers, and consumer products. I've been here in South Korea for 20 years, where I've established a niche manufacturing company and an engineering consultancy. During pandemic I've sequestered myself here in my home office and laboratory, keeping busy on engineering projects and writing technical articles in my free time.

![](images/chris-mugshot-240.jpg)

## Notes
Note 1. Photo from this [Amazon store page](https://m.media-amazon.com/images/I/31cCF+0pj9L._AC_.jpg)
