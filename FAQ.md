# TouchScreen

### I cannot place my touchscreen, something block it on the lower part.
You must break the parts that blocked the touchscreen with a clamp and remove them. It will not impact the stability of the block.


# LMT

### How to connect a LMT to a gate ?
This functionnality is already implemented in the Gate script. After creating your Gate object (see [this script](https://github.com/fdechaumont/micecraft/blob/main/src/micecraft/devices/gate/Gate.py#L311), use the methods `.setLMTSideA(True)` or `.LMTSideB(True)` to tell the gate there is a LMT on the specified side. Everything else is already taken care of.
