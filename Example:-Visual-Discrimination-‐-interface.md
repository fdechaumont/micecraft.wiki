The code [HERE](https://github.com/fdechaumont/micecraft/tree/main/src/micecraft/examples/experiments/visualdiscrimination) creates a visual interface for real-time monitoring and interaction with the touchscreen-based discrimination task for mice.

**This is the code you need to start in order to get the visual interface and the running experiment.**

While the experiment logic can run independently (relying on logs for monitoring), this script offers a graphical user interface (GUI) to visualize the animals' positions, the status of the experimental rooms, and provides a context menu for manual control over the experiment. Running this script will automatically start the underlying experiment logic by instantiating the VisualDiscriminationExample class from [here](https://github.com/fdechaumont/micecraft/wiki/Example:-Visual-Discrimination-‐-experiment).

### Context for the code
The application window displays a simplified top-down view of the experimental setup. Mice are represented as colored rectangle, and their movements between a home area and testing rooms are animated. The status of various hardware components like gates and water pumps is also visually represented, but not the touchscreen.

A key feature of this interface is the right-click context menu, which provides extensive control over the experiment. Users can:
* open or close gates
* force an animal to proceed to the next experimental phase
* adjust parameters for individual gates
* manually trigger touchscreen events for debugging or intervention
* see and change the images attributed for any animal
* see the phase progression of each animal in the experiment

### How to setup and modify this example
The visual setup is defined within the `VisualDiscriminationExampleInterface.start` method. The rooms are defined and positioned on the screen individually. You can add more `VisualRoom` instances and adjust their gate_pos and orientation to match your physical setup.

### Experiment logic and classes presentation
This script runs in a separate thread to continuously update the GUI, reflecting the current state of the experiment managed by the `VisualDiscriminationExample` class.
* `VisualDiscriminationExampleInterface`: The main class for the PyQt5 application. It manages the window, widgets, drawing events, and the context menu. It holds an instance of VisualDiscriminationExample to interact with the experiment's backend.
* `UserAction`: A simple wrapper class to link a QAction from the context menu to a function call with its arguments. It standardizes how user interactions from the GUI are executed and logged.
* `VisualRoom`: Represents the visual components of a single experimental room. It contains visual objects like `WWGate` (gate), `Block` (the room itself), and `WWWPump` (water pump). It binds these visual elements to their corresponding hardware logic objects in the main experiment.
* `WWMouse2`: A visual representation of a mouse. It handles the drawing and animation of the animal on the screen. Its position is updated based on the location of the real mouse in the experiment.
