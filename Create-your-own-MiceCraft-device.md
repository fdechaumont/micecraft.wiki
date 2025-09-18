In this example, we will create a simple device based on Arduino. We will base this example by re-creating a simple version of the [[Lever]] of MiceCraft.

# Creating a device in MiceCraft

To create a device for MiceCraft, we need to write at least:
1. The arduino code.
2. A python code able to communicate with your device. If you use the [[ComManager]] this is super easy, and the connection/deconnection is managed for you.


Then you can extend the functionalities of your device by adding the followings options:
* Alarm management
* Creating a Widget to insert your device in the Graphical interface:
  * providing live visual feedback / monitoring of the state of your device.
  * displaying alarms linked to your device.
  * adding right-click menu on your widget to let people control it from the interface (and enable [[Testing experiment without animals]] )
* A description and blueprints to reproduce your hardware.

## Writing the python-side driver.

Practically, you may start by the arduino code, and you will surely go back and forth between your arduino code and your driver code as you implement function. For the purpose of the example, we start by writing the driver.

### The driver
First, let's define what our driver will have to manage:

> [!IMPORTANT]  
> * It will receive the press and release state from the arduino
> * The lever is equiped with a LED that the user can control, so it can send the lightOn and lightOff state to the arduino

* We first create a python file with the definition of our device as an object, so that user can instantiate it in their code.
* We also add the communication component and its callback (listener is quite inspired by the java listener idea)

the first piece of code:
```python
import logging
from micecraft.soft.ComManager.ComManager import ComManager
from micecraft.soft.DeviceEvent.DeviceEvent import DeviceEvent

class Lever(object):

    def __init__(self, comPort, name="Lever"):
        
        # instantiate the ComManager to send/receive commands to/from the arduino
        self.comManager = ComManager( comPort, self.comListener, alarmName = "Lever" )
```
> [!NOTE]
> the default bauds rate of the ComManager is 115200. you can change it with the argument _baudrate=_.

We will now define the _self.comListener_ function. In this comListener callback, we want to receive the "press" and "release" messages.

```python
    def comListener(self , event ):
                        
        if event.description == "release":
            self.release()
                        
        if event.description == "press":
            self.press()
```

We now need to implement the _self.release()_ and _self.press()_ functions.
* In those function we will fire an event to the devices that are connected (listening) to our Lever.

> [!IMPORTANT]
> * Several objects in the user code can register to listen to your device. This is up to the design of your user.
> * The user is expecting a [[DeviceEvent]] as an argument for its callback. A [[DeviceEvent]] provides the generic name of the device, the device object itself, a description as a string, and a data field that you can customize. A timestamp is also generated when you instantiate the object.

```python
    def release(self):
        self.fireEvent( DeviceEvent( "Lever", self, "lever release", data="release" ) )
            
    def press(self):
        self.fireEvent( DeviceEvent( "Lever", self, "lever press", data="press" ) )
        
```

> [!NOTE]
> If you look at the real code of the lever, you will see it is a bit more complicated as there is a [debouncer](https://docs.arduino.cc/built-in-examples/digital/Debounce/) included to avoid multiple messages if the lever is hit twice in a very short time.

We now need to create the fireEvent() method:
```python
    def fireEvent(self, deviceEvent ):
        for listener in self.deviceListenerList:
            listener( deviceEvent )
```

As you see, there is a _self.deviceListenerList_ that needs to be defined. We will add it to the constructor, and we create 2 functions to add and remove the listener to our device:
```python
    def addDeviceListener(self , listener ):
        self.deviceListenerList.append( listener )
        
    def removeDeviceListener(self , listener ):
        self.deviceListenerList.remove( listener )
```


# Other hardware

## Raspberry Pi:
You can create a more complex device with a Raspberry Pi. The [[Touch Screen]] is build around this device, check its code to see how it works. To put it in a nutshell, the only difference is that the Raspberry will most probably be driven with a Python code, and you need to set some system setting to load your code at startup, enable serial communication. The main idea is the same as in this example.
