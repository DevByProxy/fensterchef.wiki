### Location

You can configure _fensterchef_ through the default configuration file in `~/.config/fensterchef/fensterchef.config`.

You may also specify the path of this file through the program option `--config FILE`.

### Default configuration file

This is the default configuration file layed out:
```
[general]
overlap-percentage 80

[startup]
# No startup programs

[tiling]
auto-remove-void false
auto-fill-void true

[font]
name Mono

[border]
size 0

[gaps]
inner 0
outer 0

[notification]
duration 2
padding 6
border-color #000000
border-size 1
foreground #000000
background #ffffff

[mouse]
resize-tolerance 8
modifiers Mod4

ignore-modifiers Lock Mod2 Mod3 Mod5
LeftButton initiate-resize
MiddleButton minimize-window
RightButton initiate-move

[keyboard]
modifiers Mod4
ignore-modifiers Lock Mod2 Mod3 Mod5

Shift+r reload-configuration
a parent-frame
b child-frame
Shift+a root-frame
q close-window
Minus minimize-window
n next-window
p previous-window
r remove-frame
Shift+Space toggle-tiling
Space toggle-focus
f toggle-fullscreen
v split-horizontally
s split-vertically
k focus-up
h focus-left
l focus-right
j focus-down
Shift+k exchange-up
Shift+h exchange-left
Shift+l exchange-right
Shift+j exchange-down
w show-window-list
Return run [ -n "$TERMINAL" ] && "$TERMINAL" || xterm
```

### Syntax

You enter a section using the `[section]` syntax and can then define values that depend on the section.
A section may be declared twice, then the second one appends to the first one.

A comment can be entered by starting a line with `#`.

The variables to put under a section have a specific data type described below.
Note that strings are never put into quotes, they simply go from the start to
the end of the line or the next semicolon.

Generally the syntax for variables under sections is `name value`.

Upper case and lower case is ignored. The exception is for strings.

### Data types

#### boolean

Either true or false value, possible values are: `on off true false yes no`.

#### string

A text string, can be anything but note that trailing and leading whitespace is ignored.

#### integer

Base 10 integer, for example: `31`, `-888` or `0`.

#### color

Color in the format `#XXXXXX` where each `X` is a hexadecimal digit, for example: `#000000`, #1a2b3c` or `#deadaf`

#### modifiers

Key modifiers separated by `+`, possible modifiers are: `None Ctrl Control Shift Alt Super CapsLock Lock Mod1 Mod2 Mod3 Mod4 Mod5` and an example would be: `Control+Shift`.

Note that some modifiers are equivalent, most notably: `Alt (Mod1)`, `Super (Mod4)`, `CapsLock (Lock)`.

To get more information about the meaning of `Mod1` to `Mod5` try:

```
$ xmodmap -pm
```

This shows what they are mapped to.

#### binding

A binding consists of three parts and one optional part: The modifiers, the
key symbol or button and the actions to execute. The optional part is either
`--release` or `--transparent` or both.

Look at this example:

```
[keyboard]
Mod4+Shift+v split-vertically ; focus-right
```

This will split the current frame and move to the right frame (the default is to always start on the left).  
Notice the three parts, first comes `Mod4+Shift`, then (separated by `+`) comes the key symbol `v` and then the actions separated by `;`.  
The key symbol can also be a modifier itself which makes it possible to bind the `Shift` key or similar.

Another example:
```
[mouse]
LeftButton --transparent focus-window
```

This focuse the pressed window but also sends the button event to the pressed window.

### Sections

### \[General\]

Configure general and miscallenous things.

#### overlap-percentage _integer_ (default: 80)

This defines what it means for a floating window to _cover_ a monitor.
The default is 80%, meaning a window _covers_ a monitor when it intersects at least 80% of the monitor.

This is only used when moving from a frame to a frame on another monitor.
When there is such window there, it will be focused.

For example, set this to 101 to completely disable this effect or 0 to consider all floating windows to cover a monitor.
The second example is not recommend as even windows that do not cover the monitor are considered overlapping then.
A third sensible value is 100 so that this effect only occurs for fullscreen windows.

### \[Startup\]

Set actions to run when fensterchef starts.
There is no special values here, just write the actions, for example:
```
[startup]
run xterm
```

This is no place to make a starting window layout sadly, for instance:
```
[startup]
split-horizontally
run xterm
focus-right
run firefox
```

This does not work! Yes, the frame is split horizontally and xterm as well
as firefox open but they will now most likely be _both_ in the right frame or
more precisely the one that was slower to open.

### \[Tiling\]

Control how the tiling should behave.

#### auto-remove-void _boolean_ (default: `false`)

Set this to _true_ so when a window is hidden within a frame, the frame should automatically close.  
This option takes priority over **auto-fill-void**.

#### auto-fill-void _boolean_ (default: `true`)

Set this to _true_ so when a window is hidden within a frame, the frame should automatically show a currently hidding tiling window.

### \[Font\]

#### name _string_ (default: `Mono`)

This is the name of the font in font configuration ([fontconfig](https://fontconfig.pages.freedesktop.org/fontconfig/fontconfig-user.html)) format.

##### Example:

```
[font]
name Mono:size=12
```

### \[Border\]

Control the borders around tiling and floating windows.

#### size _integer_ (default: `0`)

This is the width of the border around all tiling and floating windows.  
For example, a width of 2 would add 2 pixel wide borders around such windows.

#### color _color_ (default: unused)

This is the color of the border when a window is not focused.

#### focus-color _color_ (default: unused)

This is the color of the border when a window is focused.

### \[Gaps\]

Control the gaps between tiling windows.

#### inner _integer_ _integer_ _integer_ _integer_  (default: `0`)

The inner gaps are applied to the space in between frames, setting this to _1_ for example would mean that there is a 1 pixel gap between all frames.

You may supply a single integer, two integers or four, here is how these case are handled:
- `4` -> `4 4 4 4`
- `1 2` -> `1 2 1 2`
- `3 4 5 6` -> `3 4 5 6`

The integers express the width of the gaps in pixels of the left, top, right, bottom respectively.

#### outer _integer_ _integer_ _integer_ _integer_ (default: `0`)

The outer gaps are applied where the frames touch the monitor they are inside of,
setting this to _3_ for example would mean there is a 3 pixel gap at the edges of the monitors.

### \[Notification\]

Style the notification window and window list window.

Below, _notification window_ will refer to both.

#### duration _integer_ (default: `3`)

This is the duration _in seconds_ a notification window stays visible for.

#### padding _integer_ (default: `6`)

This is the amount of space between the text within the notifaction window and its borders

#### border-size _integer_ (default: `1`)

This the width of the border around the notification window.

#### border-color _color_ (default: `#000000`)

This is the color of the border around the notification window.

#### foreground _color_ (default: `#000000`)

This is the color of the text of the notification window

#### background _color_ (default: `#ffffff`)

This is the background behind the text of the notification window

### \[Mouse\]

Set mouse bindings. In this section, the below variables can be set.
One can also freely type mouse bindings using the binding data type.

#### resize-tolerance *integer* (default: `8`)

How many pixels of inset to consider for `initiate-resize`.

#### modifiers _modifiers_ (default: `Mod4`)

The here given modifiers will affect the following defined key bindings and _merge-default_.
Simply said, the modifiers given are added on top of the given modifiers of each key binding.

#### ignore-modifiers _modifiers_ (default: `Lock+Mod2+Mod3+Mod5`)

The modifiers to ignore when receiving a button event.
For example, setting this to `Lock` makes it so `CapsLock` does not affect key events.

### \[Keyboard\]

Set key bindings. In this section, the below variables can be set.
One can also freely type key bindings using the binding data type.

#### modifiers _modifiers_ (default: `Mod4`)

The here given modifiers will affect the following defined key bindings and _merge-default_.
Simply said, the modifiers given are added on top of the given modifiers of each key binding.

#### ignore-modifiers _modifiers_ (default: `Lock+Mod2+Mod3+Mod5`)

The modifiers to ignore when receiving a key event.
For example, setting this to `Lock` makes it so `CapsLock` does not affect key events.
If not set, then pressing a key while `CapsLock` is down would cause a keybindinding not specifying `CapsLock` as modifier to be ignored.

#### merge-default

Merge the default key bindings into the configuration.

For example to set the default key bindings but use `Alt` as the main modifier:

```
[keyboard]
modifiers Alt
merge-default
```

## 4\. Actions

Actions are linked to bindings and chaining them allows for rich custom features.

### none

Placeholder action that does nothing.

### reload-configuration

Reloads the user configuration.

### next-window

Puts the next window into the currently selected frame.

### previous-window

Puts the previous window into the currently selected frame.

### remove-frame

Remove the currently selected frame.

### toggle-tiling
If the focused window is a tiling window, it will be popped out and then either
be assigned the previous window mode or the floating mode.  
If not a tiling window, it will be placed into the currently selected frame.

### traverse-focus

Traverse the focus chain of the currently visible windows.

### toggle-fullscreen

Toggle a window between fullscreen and its previous window mode.

### split-horizontally

Split the currently selected frame in half and put it on the left. Create a second frame that is on the right.

### split-vertically

Split the currently selected frame in half and put it on the top. Create a second frame that is on the bottom.

### initiate-move

Start moving a window with the mouse by dragging. This can be cancelled by pressing another mouse button.

### initiate-resize

Start moving/resizing a window with the mouse by dragging. This can be cancelled by pressing another mouse button.
It is automatically decided what edge should be moved or if the entire window should be moved based on the
`mouse.resize-tolerance`.

### resize-by *integer* *integer* *integer* *integer*

Resizes the edges of the current window. The values are in the order:
left, top, right, bottom. To inflate/deflate a window for example do:
```
[Keyboard]
# Inflate
e resize-by 10 10 10 10
# Deflate
Shift+e resize-by -10 -10 -10 -10
```

### focus-up

Move from the currently selected frame to the one above it.

### focus-left

Move from the currently selected frame to the one left of it.

### focus-right

Move from the currently selected frame to the one right of it.

### focus-down

Move from the currently selected frame to the one below it.

### exchange-up

Swap the currently selected frame with the above frame.

### exchange-left

Swap the currently selected frame with the left frame.

### exchange-right

Swap the currently selected frame with the right frame.

### exchange-down

Swap the currently selected frame with the below frame.

### show-window-list

Show the interactive window list to view all windows that were ever visible and select a window.

### run _string_

Run a shell command.

### show-message _string_

Show a message on screen.

### show-message-run _string_

Show a message on screen but get the text to show from a shell command.

This would for example show the current date when `Super+a` is pressed or the name of the currently focused window when `Super+Shift+a` is pressed:

```
[keyboard]
modifiers Super
a show-message-run date
Shift+a show-message-run xdotool getwindowfocus getwindowname
```

### quit

Quit the window manager.
