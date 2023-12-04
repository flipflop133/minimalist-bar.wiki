By default, the bar will try to read the config file here, you can also pass the `--config` argument to specify another path.
# Modules
## Battery Module
The battery module displays the current level of battery as well as a corresponding icon. It is configured with the following options:
### Options
- battery: `BAT0`

You can find your battery name at this path `/sys/class/power_supply/`
## Date Module

The date module displays the current date and time. It is configured with the following options:
### Options
- format: `%a %d %I:%M`

The format in which the date and time are displayed. In the example, it is set to `%a %d %I:%M`.

## Network Module

The network module provides information about the network connection. It is configured with the following option:
### Options
- interface: `wlan0`

Specifies the network interface to monitor. In the example, it is set to "wlan0".
You can find yours using the following command: `ip link`
## Bluetooth Module

The Bluetooth module provides information about the Bluetooth status.
## Volume Module

The volume module displays information about the system's audio volume.
## Mic Module

The mic module provides information about the microphone status.
## Media Module

The media module displays information about the currently playing media. It has the following options:
### Options
- position: `center`

Specifies the position of the media information on the status bar (e.g., "center").
- title-max-length: `15`

Sets the maximum length of the media title.
- artist-max-length: `15`
    
Sets the maximum length of the artist name.

# General Configuration

The general configuration section includes options that affect the overall appearance and behavior of the status bar. These options include:

    Background Color
    Foreground Color
    Workspace Color
    Workspace Color (Urgent)
    Workspace Padding
    Right Padding
    Module Left Padding
    Font Name
    Font Size
    Bar Position
    Bar Height

Feel free to customize these settings according to your preferences.

This documentation serves as a guide for understanding and modifying the configuration of the status bar. Adjustments can be made by editing the respective values in the JSON file.

An example configuration file can be found at the root of this repository.