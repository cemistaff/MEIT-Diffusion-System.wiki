## Turning the system on

To turn on the diffusion system, open the &quot;MEIT Diffusion System.app&quot; or open the &quot;MEIT Diffusion System&quot; Max project.   After opening the app, turn DSP on so that the audio can run through Max.

## Routing inputs

To route inputs either press the record button on the Mackie MCU faders.  Each input should correspond to an output chennel on the diffusion desk-- _for example input 5 will correspond with output 5_.

### The routing window

The routing window allows you to spatially diffuse an input channel to any number of output channels.  To route the selected input channel to an output either mark the check-box next to the represented speaker or move the number-box to the level you would like to send to that speaker.   

#### Using the keyboard to navigate
While in the routing window, you may use the left and right arrow keys on the keyboard to move between selected inputs.

#### Speaker groups

The routing window also has a menu on the left-hand side that contains speaker groups.  These groups will assign the input to all of the speakers in the group.

#### Recording busses

## Attenuating Outputs

### Fader groups

### The master fader

### Linking and unlinking MCU faders

## Preset Lists

### Creating a new scene

### Saving a scene

### Recalling a scene

### Saving and recalling a preset list

## Diffusion Recording

### Saving and recalling recordings

### Speaker View

## Qlab/OSC integration

Scene selection and the master fader are controllable via OSC in the diffusion mixer.  This is to allow one person to run a show a task on a different machine-- for instance, doing lights.  The system is set to receive OSC messages on port 4000 and looks to the messages masterFader/{value} and cue/{value}.