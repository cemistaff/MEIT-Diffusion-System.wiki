## Turning the system on

To turn on the diffusion system, open the &quot;MEIT Diffusion System.app&quot; or open the &quot;MEIT Diffusion System&quot; Max project.   After opening the app, turn DSP on so that the audio can run through Max.

## Routing inputs

To route inputs either press the record button on the Mackie MCU faders.  Each input should correspond

### The routing window

#### Using the keyboard to navigate

### Speaker groups

### Recording busses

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