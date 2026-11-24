<!--# What is MiceCraft ? -->

Micecraft is a Python package made to let researchers create their own social behavioral experiments with mice or rats in a modular and flexible way. 
It synchronizes several standard building blocks together e.g. feeders, nose pokes, gates, water pums, touchscreens and hopefully even more in the future ! Each device is an open standard for low cost & better reproducibility.
For instance, (see Example 1 below)
Micecraft is designed to be : 
* Ethic: animals live in a large area in groups, get to a test zone voluntarily, are subject to minimal food/water restictions or human manipulations. Less stressed animals produce more accurate results ! 
* Intuitive: a live interface allows to monitor experiments easily, live reports are emitted. Your experiment can thus be improved as fast as possible !
* Exhaustive: experiments run 24/7, they are compatible with the [Live Mouse Tracker](https://micecraft.org/lmt/),   . In the end, you get the maximum out of each experiment.
In short, Micecraft is made to free the imagination of behaviorists ! It let scientists focus on their protocol by handling all the basic hardware or software tasks.



MiceCraft is designed to ease the creation of experiments from the hardware and software side. Currently, 

# The MiceCraft eco-system

The goal of MiceCraft is to provided everything you need to create, control, monitor and analyze your rodent experiments. Live.

MiceCraft:
* Create your experiment
* Test it
* Print it
* Monitor
* Control
* Analyse


https://github.com/user-attachments/assets/996a2efa-cfd9-4ce0-a20c-057b2868a2fa


An example of a MiceCraft experiment.
* Top: schematic view of the experiment. In this interface you can watch the current location of mice, see current state of devices, use control to create manual actions, see live results.
* Bottom view: 



## Devices included in MiceCraft

Here is the list of devices supported by MiceCraft:

| Device name | Description |
| --- | ---- |
| [[Device: Fed 3]] | The original Fed 3 device to deliver pellets with 2 nose pokes |
| [[Device: Lever]] | Lever press device |
| [[Device: Light]] | Simple lightning module with 3 leds |
| [[Device: Gate]] | Sorts the animals in the experiment. Allow access to animals to specific area, limit number of animals. |
| [[Device: Room Sensor]] | Reads temperature, humidity, light, shocks, noise level of the environment |
| [[Device: Touch Screen]] | Touch screen device |
| [[Device: Water Pump]] | Provide water/sugar+water/liquids. Can flush delivery. |
| [[Device: TTL]] | Sends TTL signals via Arduino |
| Your device | See [[Create your own MiceCraft device]] section |

## Software included in MiceCraft

| Category | Name (ClassName) | Description |
| --- | --- | ---- |
| Helpers | [[Website]] | Manage the creation of online reports to expose your results.  |
| Network | [[ftpUploader]] | Uploads website to your servers.  |
| Alarm | [[Alarm]] | Manage device failure & recovery. Sends emails and provides visual display through [[Alarm: Visual display]]  |
| Graphics | [[Alarm: Visual display]] | Graphics user interface for alarms  |
| Results | [[MiniStats]] | Statistics dedicated to behavior analysis |
| Results | [[LogAnalyser]] | Parse exeperiments log to produce results |
| Report | [[LogAnalyser]] | Get the number of missed reading in gates |




## Extends with your device

MiceCraft handles everything you don't want to deal with like the Gates, the alarms (...). Now you want to plug you super-specific device from your lab into MiceCraft so that everythings runs together. That's quite simple ! Look at the [[Create your own MiceCraft device]] section.
Then, if you want to advertise you MiceCraft device and make it popular, I will be happy to add it in the list.

# Experiment examples

- exp1
- exp2

# Setting up an experiment

## Creating your protocol

## Creating your visual monitoring interface

## Creating your analysis pipeline

The MiceCraft-Reports let you create reports on you experiments. 

