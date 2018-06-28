
# What is Sway?

Sway is a tiling window manager for Wayland. It is based on the i3 tiling 
window manager (which does not support Wayland).

We have included Sway in Citadel as a secondary option for users who prefer not 
to use GNOME. 

Sway does not provide a full desktop environment. Some features that are 
normally expected in a desktop environment are fulfilled either by running
command-line applications or through the integration of additional tools. Where 
possible, we plan to implement tools to make some common tasks
easier for the user. 

# Enabling the Sway session

Currently, enabling the Sway session requires making changes to the
GDM configuration in Citadel. In the future, it will be easier
to setup a default session persistently.

To enable Sway as a session option, disable automatic login by commenting out
the following lines in `/etc/gdm/custom.conf`:
```
AutomaticLoginEnable=true
AutomaticLogin=citadel
```

**NOTE:** The Citadel root filesystem must be mounted read-write to change this
configuration file. Also, these changes won't persist between updates 
to the Citadel root filesytem. 

After rebooting, you will be presented with a login screen that has the option
to change the session. 

## Switching sessions

It is important to note that changing between GNOME and Sway (and vice versa)
without rebooting may cause problems. This is related to PulseAudio -- 
the systemd-nspawn setup requires the PulseAudio socket to be mounted prior to 
launching containers. Changing sessions without rebooting may cause the socket 
to not be mounted -- this may prevent containers from launching or may cause 
sound to be unavailable in the session.

# Basic keyboard shortcuts

The Sway modifier key is the *Super* (Windows) key. Each shortcut is a 
combination of *Super* and some other key.

- Opening a terminal in the current realm: Super+Enter
- Opening a Citadel terminal: Super+Shift+Enter
- Opening the desktop launcher (Rofi): Super+d
- Opening Nautilus in the current realm: Super+n
- Locking the screen: Suoer+9

The full configuration can be found in `/etc/sway/config` within Citadel. If 
anything changes from this documentation, the config file is the canonical
source.

# Sway workspaces

Sway supports multiple workspaces (and even multiple displays). Windows can be
moved from workspace to workspace, where they will be displayed according to
whatever window management mode(s) are enabled for the workspace in question.

## Workspace navigation

To navigate to a workspace, press *Super* + the workspace number. This works for
workspaces 1-8 (Super+8 selects the 8th workspace).

## Moving windows between workspaces

To move the focused window to another workspace, press Super + Shift + the 
workspace number (Super+Shift+8 will move the window to the 8th workspace).

# Sway window management modes

## Window focus

Window focusing is done using the keyboard (or mouse). The same shortcuts 
apply to each mode. Pressing the *Super* key + an arrow key will move the 
focus in the direction of the arrow. The VIM directional keys (`hjkl`) are 
also supported.

## Tiling

Tiling mode is the default. In this mode, the entire workspace is divided among 
the open windows. The windows can be arranged horizontally or vertically.


- Tiling windows vertically: Super+v
- Tiling windows horizontally: Super+b
- Cycling back to tiling mode when another mode is enabled: Super+e

It is also possible to cycle between horizontal and vertical splits in tiling
mode with the Super+e shortcut.

## Tabbed

Windows are tabbed horizontally. One window/tab is displayed at a time.

- Enabling tabbed mode: Super+w

## Stacked

Windows are stacked vertically. As with the tabbed mode, one window is 
displayed at a time.

- Enabling stacked mode: Super+s

## Floating

This is similar to how other desktops manage windows. Some applications that
open pop-ups or multiple windows are best run in floating mode.

- Enabling floating mode: Super+Shift+Space

### Floating window resizing

Floating windows can be resized using the *Super+r* shortcut on the focused 
window. This puts the window into resize mode. The arrow keys can then be used
to resize the window. Pressing the *Esc* key will exit this mode.

# Caveats and bugs

Citadel includes the last stable release of Sway (0.15.x) that is based on 
the `wlc` Wayland compositor library. This library has some known limitations
and bugs. While known of the bugs are fatal, sometimes they result in weird
behavior that must be managed -- such as very small pop-ups that must be 
resized using the Window resizing shortcut (*Super+r*).

The Sway team and others have created their own Wayland compositor library 
(`wlroots`) that addresses the limitations of `wlc` as well as bringing many
new improvements and features. They are working towards Sway version 1.0, that
is based on the new library. Sway 1.0 is currently in alpha but will be 
released soon. When it is stable, Citadel will be upgraded to include it.

## Status bar

Sway includes a status bar that will display information about network 
connections, volume level, battery levels, etc. The status bar (`swaybar`) does
not contain any logic to query these status items by itself, requiring that
third-party status tools are used to gather updated status information and 
present information to display on the status bar. The status items are 
displayed textually.

`sgstatus` is a tool that was written to present status information in a
graphical format. It will uses some of the same methods of querying status info
as the GNOME shell. It also does this on-demand by listening for events instead
of repeatedly querying for status updates on a periodic basis (like other 
status tools). It will interact with the Sway status bar by querying status 
information and then sending icons that reflect the status to be displayed by
the status bar.

**NOTE:** This is a work in progress -- there are some known bugs and missing 
features.

## Launching applications

Currently, applications are launched using a combination of the Rofi launcher 
and a wrapper we wrote called `sgmenu` that will find the desktop applications
and launch them properly in realms.

## Default window modes for applications

Sway can be configured to set default modes for specific applications. Some 
applications just work better in floating mode. We will likely include 
application settings for applications that are known to work better in floating
mode. 

It is still possible to change the mode manually when an application 
is running.

## Connecting to wifi

Sway, like other tiling window managers, does not include native tools for 
connecting to the network. Command-line tools such as `nmtui` are normally used
to connect to wifi because the graphical tools provided by GNOME do not work 
in Sway. However, `nmtui` brings in a bunch of unwanted dependencies so in
the interest of keeping Citadel minimal, `nmtui` is not included in Citadel.

Currently, there are two ways to configure a wifi connection. The first is to
set it up in GNOME prior to starting Sway. The second is to use the `nmcli`
command line tool with the Citadel terminal.

Some easier options are being explored to address this in the future. 

### Connecting to wifi with nmcli

Run the following commands in the Citadel terminal to connect to a wifi network
in Sway:
```
$ nmcli device wifi rescan
$ nmcli device wifi list
$ nmcli device wifi connect <ssid> --ask
```

The `--ask` flag will cause `nmcli` to prompt you for the wifi password.

