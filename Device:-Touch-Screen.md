The touchscreen is a device that can display anything and handle touch events by animals. Images can be displayed in grid layouts, at specific XY coordinates or moving.

** PHOTO **
<!-- <img width="313" height="265" alt="image" src="https://github.com/user-attachments/assets/a90872b4-5ea9-48c7-9a5b-3e16e01deca2" /> --> 

> [!NOTE]
> This device is design for both Mice and Rats thanks to different operational modes.

- [x] Documentation
- [x] Examples
- [ ] Blueprint
- [ ] Manage Alarms
- [ ] Auto-Reconnect

## Events Handling
When an animal (or user) touches the screen, the TouchScreen fires a DeviceEvent[^1]. The event.description string indicates the type of touch:

* Grid-based image
    * exact string: "symbol touched" + _data_
    * _data_: (image_name, image_id, grid_x, grid_y, touch_x, touch_y)

* XY-based image
    * exact string: "symbol xy touched" + _data_
    * _data_: (image_name, image_id, image_center_x, image_center_y, touch_x, touch_y)

* Device Error
    * exact string: "traceback"

## Image Configuration
* Grid-based image
    * method: setImage(id, x, y)
    * places a predefined image ID at a specific grid coordinate (x, y)
* XY based image
    * method: setXYImage(name, id, centerX, centerY, rotation, scale)
    * places an image on precise centered pixel coordinates (centerX, centerY) with rotation and scaling options
* Remove all images (black screen)
    * method: clear()
    * remove all displayed images
* Remove grid-based image
    * method: removeImage(x, y)
    * removes the image at the specified grid coordinate
* Remove XY-based image
    * removeXYImage(name)
    * removes a specific XY image by its unique name

> [!TIP]
> The screen size is 1920 x 1080 pixels.

## Blueprints:

> [!NOTE]
> Will be released on publication


# Example:

In this example, we create a touchscreen, and we listen to its events.

> [!IMPORTANT]
> You need to check the COM port where the device is connected.

```python
from micecraft.devices.touchscreen.TouchScreen import TouchScreen


if __name__ == "__main__":

    # 1. Initialize the TouchScreen
    ts = TouchScreen(comPort="COM39")

    # 2. Define a listener for touch events
    def my_listener(event):
        if "symbol touched" in event.description:
            img_name, img_id, center_x, center_y, touch_x, touch_y = event.data
            name_info = f"Touched {img_name} image ID: {img_id}"
            center_info = f"Image center: ({center_x}, {center_y})"
            touch_info = f"Touch point: ({touch_x}, {touch_y})"
            print(f"{name_info}, {center_info}, {touch_info}")

    # 3. Add the listener to the created TouchScreen
    ts.addDeviceListener(my_listener)

    # 5. Clear screen
    ts.clear()

    # 6. Display images on left and right
    center_x = 1920 / 2
    center_y = 750
    half_size = 400

    ts.setXYImage(
        name="example_left_image",
        id=0,
        centerX=center_x - half_size,
        centerY=center_y,
        rotation=0,
        scale=1,
    )

    ts.setXYImage(
        name="example_right_image",
        id=1,
        centerX=center_x + half_size,
        centerY=center_y,
        rotation=0,
        scale=1,
    )

    # 7. Shutdown the TouchScreen after testing
    input("Press enter to stop the test")
    ts.shutdown()

```


## Features

### Configuration & Modes
* setConfig(nbCols, nbRows, imageSize): Defines the grid layout and the size of the images displayed within the grid.
* setMouseMode() / setRatMode(): Configures animal mode of the touchscreen.
* setNormalMode(): Disables any special rotation of touch coordinates.
* setTransparency(transparency): Sets the transparency level (0.0 to 1.0) for displayed images.
* ping(): Sends a heartbeat to the device to check connectivity.
* showCalibration(bool): Toggles the visibility of calibration points and pointers on the hardware device.
addDeviceListener(listener): Registers a callback function that receives DeviceEvent objects when the screen is touched or a system event occurs.

> [!TIP]
> If the TouchScreen display red lines on the screen, they are calibrations lines. To remove them, use the showCalibration method with _False_ as input.

# Requirements
Hardware: Serial device (e.g., Raspberry Pi UART or Prolific PL2303GC USB-to-Serial).
Baudrate: 115,200 (handled automatically by ComManager).

### Standalone example code
To run a an example of the TouchScreen, you need to setup it in a standalone QT app. Full code here:

```python
import threading
import time
import traceback
import sys

from micecraft.devices.lever.Lever import Lever
from micecraft.soft.gui.Wall import Wall, WallSide, WallType
from micecraft.soft.gui.WLever import WLever
from micecraft.soft.gui.WBlock import WBlock
from PyQt6.QtWidgets import QWidget, QApplication
from PyQt6 import QtCore
from PyQt6.QtGui import QPainter, QPaintEvent


class WVisualExperiment(QWidget):
    
    refresher = QtCore.pyqtSignal()
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.shuttingDown = False
        
        print("Starting visual experiment...")
                
    def shutdown(self):
        
        print("Exiting...")
        self.shuttingDown = True
        self.lever.shutdown()
        print("Done.")
        
    
    def on_refresh_data(self):
        
        self.update()
    
    def monitorGUI(self):
        
        while( self.shuttingDown == False ):            
    
            self.refresher.emit()            
            time.sleep( 0.1 )      
            
    def listener(self , event ):
        print ( f"Event received: {event}" )
            
    def start(self ):
        
        # Definition of the visual elements
        
        block = WBlock( 0,0 , self )
        block.setName("Box")
        block.addWall( Wall ( WallSide.RIGHT ) )
        block.addWall( Wall ( WallSide.BOTTOM, wallType = WallType.GRID ) )
        block.addWall( Wall ( WallSide.TOP ) )
        block.addWall( Wall ( WallSide.LEFT, wallType = WallType.DOOR ) )
        
        self.lever = Lever( "COM23" ) # Create a lever
        visualLever = WLever( 0.25,-0.3, self ) # Create the visual lever widget
        visualLever.setName("Lever")
        visualLever.bindToLever( self.lever ) # Bind visual lever to device so that it can read its state.
        
        self.lever.addDeviceListener( self.listener )
        
        self.resize(400,400)
        self.setWindowTitle( "MiceCraft - Lever display test" )
                
        self.thread = threading.Thread( target=self.monitorGUI )
        self.refresher.connect(self.on_refresh_data)
        self.thread.start()
    
    def paintEvent(self, event: QPaintEvent):
                
        super().paintEvent( event )
        painter = QPainter()        
        painter.begin(self)
        # here should be located your custom display code
        
        painter.end()
    
def excepthook(type_, value, traceback_):
        traceback.print_exception(type_, value, traceback_)
        QtCore.qFatal('')

    
if __name__ == "__main__":
    
    sys.excepthook = excepthook
    
    def exitHandler():        
        visualExperiment.shutdown()
        
    
    app = QApplication([])
    
    app.aboutToQuit.connect(exitHandler)
    visualExperiment = WVisualExperiment()
    visualExperiment.start()
    visualExperiment.show()
        
    sys.exit( app.exec() )
```

This provides the following display:

** TODO: SCREENSHOT **

Note that until you connect a touchscreen, you will see a red dot blinking on the component complaining that there is no touchscreen connected.

** TODO: SCREENSHOT **



[^1]: [DeviceEvent](https://github.com/fdechaumont/micecraft/wiki/DeviceEvent)
