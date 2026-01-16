# Introduction

In this example, we will create a simple device based on [Arduino](https://www.arduino.cc/). We will base this example by re-creating a simple version of the [[Lever]] of MiceCraft.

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

Let's code it ! 

> [!TIP]  
> Practically, you may start by the arduino code, and you will surely go back and forth between your arduino code and your driver code as you implement function. For the purpose of the example, we start by writing the python-side driver.

# Writing the python-side driver.

First, let's define what our driver will have to manage:

> [!IMPORTANT]  
> * It will receive the press and release state from the arduino. (The arduino detects the lever position with a lidar).
> * The lever is equipped with a LED that the user can control, so it can send the lightOn and lightOff state to the arduino

* We first create a python file with the definition of our device as an object, so that user can instantiate it in their code.
* We also add the communication component and its callback (listener is quite inspired by the java listener idea)


# Creating the graphical component

To provide live visual feedback / monitoring of the state of your device, and to be implemented in a general interface, you need to create a widget representing your GUI.
* Your widget will be positioned and rotated by the user. Take care about this to rotate your widget at its center and still be visible in _setGeometry_ that will clip your drawing and catch mouse events in this area.
* You can draw whatever you need during the paintEvent callback, take care not to do anything else than display in this function as it needs to be a fast-executed function, and it can be called by the system whenever it needs it.
* Add a context event, which is handy to let the user interact with your device without using keyboard.
* Support bindToDevice (here bindToLever) to attach your widget to the existing device so that you can reflect its status in the GUI.

```python
from micecraft.soft.gui.VisualDeviceAlarmStatus import VisualDeviceAlarmStatus

from PyQt6 import QtCore
from PySide6.QtGui import Qt, QColor
from PyQt6.QtWidgets import QWidget, QPushButton, QLabel, QApplication, QMenuBar, QMenu
from PyQt6.QtGui import QPaintEvent, QFont, QPen, QColor, QPainter
from PyQt6.QtCore import QRect
from PyQt6 import *

class WLever(QWidget):

    def __init__(self, x , y , *args, **kwargs):
        super().__init__( *args, **kwargs)
        
        self.x = x*200+100
        self.y = y*200+100
        self.angle = 0
        self.setGeometry( int( self.x ), int ( self.y ), 100, 100)
        self.lever = None
        self.name= "lever"
        self.visualDeviceAlarmStatus = VisualDeviceAlarmStatus()
    
    def setAngle(self , angle ):
        self.angle = angle
        self.update()
    
    def setName(self, name ):
        self.name = name
    
    def contextMenuEvent(self, event):
       
        menu = QMenu(self)
        
        if self.lever != None:
            title = menu.addAction( f"{self.name} connected to {self.lever.comManager.comPort}" )
        else:
            title = menu.addAction( f"{self.name} (no device bound)" )
        title.setDisabled(True)
                
        leverPress = menu.addAction("Simulate lever press")
        leverRelease = menu.addAction("Simulate lever release")
        switchLight = menu.addAction("Switch light")
        
        if self.lever == None:
            leverPress.setDisabled( True )
            switchLight.setDisabled( True )
        
        action = menu.exec(  event.globalPos() )
        
        if action == leverPress:            
            self.lever.press()

        if action == leverRelease:
            self.lever.release()

        if action == switchLight:            
            self.lever.switchLight()
            
    def bindToLever(self , lever ):
        self.lever = lever
    
    def paintEvent(self, event: QPaintEvent):
        
        super().paintEvent( event )
        
        painter = QPainter()
        painter.begin(self)

        painter.translate(self.width()/2,self.height()/2);
        painter.rotate(self.angle);
        painter.translate(-self.width()/2,-self.height()/2);
                
        # block
        painter.fillRect( 25+0, 50 , 50 , 50, QColor( 150 , 150, 150 ))
        painter.setPen(QtGui.QPen(QtGui.QColor(100,100,100), 4)) 
        painter.drawRect( 25+0, 50 , 50 , 50 )
        
        painter.fillRect( 25+10, 90 , 30 , 30, QColor( 220 , 100, 100))
        
        if self.lever != None:
            if self.lever.isLightOn():
                painter.fillRect( 25+0, 50 , 50 , 50, QColor( 255 , 255, 150 ))
            else:
                painter.fillRect( 25+0, 50 , 50 , 50, QColor( 50 , 50, 50 ))
            
        
        if self.lever != None:
            self.visualDeviceAlarmStatus.draw( painter, self.lever )
                
        font = QFont('Times', 10)
        font.setBold(True)
        painter.setPen(QtGui.QPen(QtGui.QColor(100,100,100), 4))
        painter.setFont( font )
        painter.drawText( QRect( 0, 0 , 100,50 ), Qt.AlignCenter, self.name )
        
        painter.end()

    def mousePressEvent(self, event):
        self.__mousePressPos = None
        self.__mouseMovePos = None
        if event.button() == Qt.MouseButton.LeftButton:            
            self.__mousePressPos = event.globalPos()
            self.__mouseMovePos = event.globalPos()

        super(WLever, self).mousePressEvent(event)
```

> [!NOTE]
> Now that your lever widget is created, you can put it in the main interface of your experiment. Check [[Device: Lever]] section to see the code to embed a lever in GUI.

# Displaying alarms linked to your device.

In the previous code, the alarm calls are the followings:

```python
    from micecraft.soft.gui.VisualDeviceAlarmStatus import VisualDeviceAlarmStatus

    # the object (that will keep for instance the state of the blinking message)
    self.visualDeviceAlarmStatus = VisualDeviceAlarmStatus()

    # in the paint section:
    self.visualDeviceAlarmStatus.draw( painter, self.lever )
```

> [!NOTE]
> Note that in the VisualDeviceAlarmStatus, the device is checked like this: 
```python
alarm = device.isAlarmOn() in your device
```
So you need to implement isAlarmOn()

# Other hardware

## Raspberry Pi:
You can create a more complex device with a Raspberry Pi. The [[Device: Touch Screen]] is build around this device, check its code to see how it works. To put it in a nutshell, the only difference is that the Raspberry will most probably be driven with a Python code, and you need to set some system setting to load your code at startup, enable serial communication. The main idea is the same as in this example.
