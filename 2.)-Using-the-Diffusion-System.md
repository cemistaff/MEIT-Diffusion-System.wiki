# The Mixing Desk
![Mixing Desk](https://github.com/cemistaff/MEIT-Diffusion-System/blob/master/MIET%20Diffusion%20System/Docs/images/MixingDesk.png)
+ **A** : Indicates if the input is receiving signal 
+ **B** : The Input/Output Number
+ **C** : Opens the <a href=https://github.com/cemistaff/MEIT-Diffusion-System/wiki/Using-the-Diffusion-System#the-routing-window>routing window</a>
+ **D** : Meter displaying and attenuating the output level for the associated output channel
+ **E** : Sets the meter to 0 dB; is mapped to the "solo" button on the MCU faders
+ **F** : Sets the meter to -inf dB; is mapped to the "mute" button on the MCU faders
+ **G** : Attenuates the master output level
+ **H** : Toggles the link between the onscreen faders and the MCU midi controller faders;  the master will remain linked
+ **I** : Changes groups of speakers to 0 dB if on and -inf dB if off
+ **J** : Displays the output level sent to the recording busses
+ **K** : The diffusion recording module
    - _K1_ : Starts and stops recording
    - _K2_ : Starts and stops playback
    - _K3_ : Saves a diffusion recording
    - _K4_ : Recalls a diffusion recording
+ **L** : Opens a graphical display of the speaker levels

# Turning the system on

To turn on the diffusion system, open the &quot;MEIT Diffusion System.app&quot; or open the &quot;MEIT Diffusion System&quot; Max project.   After opening the app, turn DSP on by pressing the **DSP** button so that the audio can run through Max.  The background of the patch will be red when DSP is off and blue on when the DSP is on.

# Inputs Management

To route inputs either press the record button on the Mackie MCU faders.  Each input should correspond to an output channel on the diffusion desk-- _for example input 5 will correspond with output 5_.

## The routing window

The routing window allows you to spatially diffuse an input channel to any number of output channels.  To route the selected input channel to an output either mark the check-box next to the represented speaker or move the number-box to the level you would like to send to that speaker.  _Below is an image describing the routing window._

![routing window](https://github.com/cemistaff/MEIT-Diffusion-System/blob/master/MIET%20Diffusion%20System/Docs/images/routingGui_annotated.png)

+ **A**: Shows the selected input channel.  This may be changed to any other input channel by typing in a number.
+ **B**: Allows the selection of sets of speakers.  These coordinate to commonly used setups in the MEIT space.
+ **C**: This menu specifies a recording bus.  These are additional output channels that can be routed to another device for recording.  At the time of writing these busses are send to the recording computer in the MEIT.
+ **D**: A graphical interface that gives a spacial map of where each output channel sends to a given speaker.
    + _D1_: The output channel
    + _D2_: A check box that will turn the speaker to 100% or off.
    + _D3_: A number box that allows for finer control of the output level than a checkbox

### Using the keyboard to navigate
While in the routing window, you may use the left and right arrow keys on the keyboard to move between selected inputs.

### Speaker groups

The routing window also has a menu on the left-hand side that contains speaker groups.  These groups will assign the input to all of the speakers in the group.

### Recording busses

Allows you to created summed busses that send to a hardware output starting after the speaker outputs.

# Managing Outputs

## Fader groups

## The master fader

## Linking and unlinking MCU faders

# Preset Lists

## Creating a new scene

## Saving a scene

## Recalling a scene

## Saving and recalling a preset list

# Diffusion Recording

## Saving and recalling recordings

# Speaker View

# Qlab/OSC integration

Scene selection and the master fader are controllable via OSC in the diffusion mixer.  This is to allow one person to run a show a task on a different machine-- for instance, doing lights.  The system is set to receive OSC messages on port 4000 and looks to the messages masterFader/{value} and cue/{value}.