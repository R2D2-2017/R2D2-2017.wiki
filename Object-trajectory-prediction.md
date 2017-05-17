[Trello link](https://trello.com/c/p8CDSNOe/32-objtrapre-object-trajectory-prediction)

# Description

This module is meant for determining the trajectory of a flying or falling object and predicting the point of impact it has on the floor. It makes use of a camera that is attached to a microcontroller to do this. A lcd screen is also connected to the microcontroller to display the results.

## Requirements
- A camera that can detect a moving object (minimal size of a tennis ball) up to 5 meter.
- Minimum screen resolution: 320x240.
- Minimum screen diagonal: 5".

## Limits of the module
- Max range: 5 meter.
- Minimum diameter object: 2,5 cm.
- Minimum 2 seconds of undisturbed flying/falling of the object.

## Process of the module
- A flying/falling object enters the FoV of the module.
- The object is detected as such.
- The speed of the object is measured.
- The trajectory is calculated.
- The point of impact is determined.
- The point of impact is shown on the screen.

### Vertical slices

- [[OBJTRAPRE01] Object detection and impact marking](https://trello.com/c/qKn8hEYQ/173-objtrapre01-object-detection-and-impact-marking)
