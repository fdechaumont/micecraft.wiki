The code given [HERE](https://github.com/fdechaumont/micecraft/tree/main/src/micecraft/examples/experiments/visualdiscrimination) run a touchscreen-based discrimination task for mice.<br>
It can work as it is, but no visual interface to follow the experiment will be provided to the user. If the logs is sufficient for you, run this code alone. If you prefer to get the visual interface along the experiment, you need this code but you need to run the code of the [visual interface](https://github.com/fdechaumont/micecraft/wiki/Example:-Visual-Discrimination-‐-interface) (it will automatically start the experiment by calling the `VisualDiscriminationExample` class).

### Context for the code

The touch screen can display 2 images on its left and right sides. A **trial** is when task is given to the mouse with a correct image to touch on the touchscreen. When the mouse achieve the given trial (depending on the phase), sugar water is given to it as a reward. If the mouse fail the trial, the experiment will wait 10 seconds before giving another trial. Only one mouse is allowed in the test room at a time. The mouse can leave the test room at any time.


### How to setup and modify this example

Parameters to change are located at the beginning of the `VisualDiscriminationExample.__init__` method, under this line:
```python
# ================ EXPERIMENT PARAMETERS ================
```

This experiment is divided into 3 phases (the END phase is not part of the experiment). They are define during the initialisation of the `VisualDiscriminationExample` class as follows:
```python
# Phases creation
# ----------------
Phase("BLACK_WHITE", 1, Criteria(accuracy=(0.9, 30)), TSImage.LIGHT)
Phase("FLOWER_PLANE", 2, Criteria(accuracy=(0.8, 100)))
Phase("REVERSAL", 3, Criteria(accuracy=(0.8, 100)), invert_image=True)
Phase("END", 4, Criteria(), invert_image=True)
```

This experiment only have one room but is design for multiple rooms if necessary. The rooms are instantiated during the initialisation of the `VisualDiscriminationExample` class as follows:
```python
# Room creation
# ----------------
wp_alpha = WaterPump(comPort="COM22")
ts_alpha = TouchScreen(comPort="COM20")
gate_alpha = Gate(
    COM_Servo="COM36",
    COM_Arduino="COM30",
    COM_RFID="COM27",
    name="gate",
    weightFactor=0.6,
    mouseAverageWeight=25,
)
Room(
    name="room_A",
    expe_data_saver=self.save_animals_data,
    video_recorder=self.record_video,
    gate=gate_alpha,
    touchscreen=ts_alpha,
    waterpump=wp_alpha,
)
```

This room creation step is important because it is here where you define which COM Port is linked to which devices. There is also the COM Port of the room sensor device in `# Global devices` to define.

> [!NOTE]
> When a room is instantiated, all its device will have the room name in their name like _roomname-devicename_ (e.g. "room_A-TouchScreen"). The "-" (6 key) is unique in the device name and can be use to separate room name from device name. Can be useful in the code, especially for listener function.

The images displayed on the touchscreen can be define when creating a Phase (to force an image for a phase for all mice) or during the initialisation of the `VisualDiscriminationExample` class:
```python
# Images choice
# ----------------
self.experiment_ts_images = [TSImage.PLANE, TSImage.FLOWER]
"""List of images that must be attributed to the animals."""
```

Images here are the ones that will be given to mouse randomly when the experiment read their RFID tag for the first time. For this experiment, a mouse can have either the FLOWER image or the PLANE image. The code image attribution is balanced and random, so that all images are attributed and no image is given more than the other (if the number of animals is a multiple of the number of images in the list, of course). To see the attribution method, look inside the `register_rfid` method of `VisualDiscriminationExample`.


Now, you have a control over a lot of parameters and can modify this example to suits your experiment expectations. If you want more tuning, especially over the room _states_ and their logic, you can modify the appropriate methods in the `Room` class, they all start by `set_state_` following by the state name. Be careful to have an INITIAL state and an EXIT state for the gate logic and to simplify your logs parsing analysis.


### Experiment logic

0.  **Data Logging**: Every event or data, such as gate entries, touchscreen interactions, rewards, etc is logged with a timestamp in a file.
1.  **Animal Creation**: The experiment waits for a mouse to enter one of the gates to create the corresponding `Animal` object with the RFID tag.
2.  **Room State**: When a mouse is in a test room, the `Room` class switch between different _states_ that follow the protocol logic. The `Room` class, based on the animal's current `Phase` and assigned `TSImage`, displays the correct and incorrect images on the touchscreen during the _TRIAL_ state.
3.  **Mouse Interaction**: The mouse makes a choice by touching one of the images.
    *   **Correct Choice**: If the mouse touches the correct image, it receives a reward (_success_ state), and the trial is recorded as a success.
    *   **Incorrect Choice**: If the mouse touches the incorrect image, a timeout period is initiated (_fail_ state), during which the mouse cannot start a new trial. The trial is recorded as a failure.
7.  **Phase Progression**: When a mouse exit the room, the script checks if the mouse has met the `Criteria` to advance to the next `Phase`. If the criteria is met, the mouse's phase is updated.

### Classes presentation

*   **`TouchScreenExperiment`**: This is the main orchestrator of the experiment. It manages the rooms, the animals, and the overall state of the experiment. It contains the listeners for hardware events (like a mouse entering a gate) that drive the experimental logic.

*   **`ExperimentSettings`**: A helper class that handles the naming and commenting of experiment sessions. It saves these details so they can be easily reloaded for subsequent sessions, ensuring consistent naming.

*   **`Room`**: Represents a single physical experimental chamber. It manages all the hardware associated with that chamber, such as the `Gate`, `TouchScreen`, and `WaterPump`.

*   **`Animal`**: Represents a single mouse in the experiment. It stores all the data relevant to that animal, including its RFID, its assigned correct image (`ts_image`), its current `phase`, and a history of all its trials and rewards.

*   **`Phase`**: Defines a specific stage of training. Each phase has a `Criteria` that an animal must meet to progress to the next phase. Phases are ordered by their `rank`.

*   **`Criteria`**: This class specifies the conditions for completing a phase. These conditions can include a minimum number of trials, a minimum number of rewards, or achieving a certain accuracy over a set number of recent trials.

*   **`TSImage`**: An enumeration (`Enum`) that defines the different images that can be displayed on the touchscreen. It provides a convenient way to manage and reference the images used in the experiment.