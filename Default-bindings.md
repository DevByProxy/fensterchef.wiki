The default modifier that needs to be used for any default binding is <kbd>Super</kbd> (<kbd>Mod4</kbd>).

Button | Description                    | Action
------ | -----------                    | ------
Left   | Start moving/resizing a window, this figures out dynamically which edge to move | `initiate-resize`
Middle | Hide a window                  | `minimize-window`
Right  | Start moving a window          | `initiate-move`


Key                                 | Description | Action
--                                  | --          | --
<kbd>Shift</kbd>+<kbd>R</kbd>       | Reload the configuration file | `reload-configuration`
<kbd>A</kbd>                        | Move to the parent frame | `parent-frame`
<kbd>B</kbd>                        | Move to child frame | `child-frame`
<kbd>Shift</kbd>+<kbd>A</kbd>       | Move to the root frame | `root-frame`
<kbd>Q</kbd>                        | Close the active window | `close-window`
<kbd>\-</kbd>                       | Minimize the active window | `minimize-window`
<kbd>N</kbd>                        | Put the next window into the current frame | `next-window`
<kbd>P</kbd>                        | Put the previous window into the current frame | `previous-window`
<kbd>R</kbd>                        | Remove the current frame | `remove-frame`
<kbd>Space</kbd>                    | Move the focus from tiling to floating and vise versa | `toggle-focus`
<kbd>Shift</kbd>+<kbd>Space</kbd>   | Make a tiling window floating and vise versa | `toggle-tiling`
<kbd>F</kbd>                        | Put a window into fullscreen or put it out of fullscreen | `toggle-fullscreen`
<kbd>V</kbd>                        | Split a frame horizontally | `split-horizontally`
<kbd>S</kbd>                        | Split a frame vertically | `split-vertically`
<kbd>K</kbd>                        | Move the focus to the frame above | `move-up`
<kbd>H</kbd>                        | Move the focus to the frame on the left | `move-left`
<kbd>L</kbd>                        | Move the focus to the frame on the right | `move-right`
<kbd>J</kbd>                        | Move the focus to the frame below | `move-down`
<kbd>Shift</kbd>+<kbd>K</kbd>       | Swap the focus frame with the frame above | `exchange-up`
<kbd>Shift</kbd>+<kbd>H</kbd>       | Swap the focus frame with the frame on the left | `exchange-left`
<kbd>Shift</kbd>+<kbd>L</kbd>       | Swap the focus frame with the frame on the right | `exchange-right`
<kbd>Shift</kbd>+<kbd>J</kbd>       | Swap the focus frame with the frame below | `exchange-down`
<kbd>Left</kbd>                     | Move a window to the left | `resize-by 20 0 -20 0`
<kbd>Up</kbd>                       | Move a window up | `resize-by 0 20 0 -20`
<kbd>Right</kbd>                    | Move a window to the right | `resize-by -20 0 20 0`
<kbd>Down</kbd>                     | Move a window down | `resize-by 0 -20 0 20`
<kbd>Shift</kbd>+<kbd>Left</kbd>    | Decrease the size of a window's left edge | `resize-by -20 0 0 0`
<kbd>Shift</kbd>+<kbd>Up</kbd>      | Decrease the size of a window's top edge | `resize-by 0 20 0 0`
<kbd>Shift</kbd>+<kbd>Right</kbd>   | Increase the size of a window's left edge | `resize-by -20 0 0 0`
<kbd>Shift</kbd>+<kbd>Down</kbd>    | Increase the size of a window's top edge | `resize-by 0 -20 0 0`
<kbd>Control</kbd>+<kbd>Left</kbd>  | Decrease the size of a window's right edge | `resize-by 0 0 -20 0`
<kbd>Control</kbd>+<kbd>Up</kbd>    | Decrease the size of a window's bottom edge | `resize-by 0 0 0 -20`
<kbd>Control</kbd>+<kbd>Right</kbd> | Increase the size of a window's right edge | `resize-by 0 0 20 0`
<kbd>Control</kbd>+<kbd>Down</kbd>  | Increase the size of a window's bottom edge | `resize-by 0 0 0 20`
<kbd>W</kbd>                        | Show the interactive window list | `show-window-list`
<kbd>Return</kbd>                   | Open a terminal window | `run [ -n "$TERMINAL" ] && "$TERMINAL" \|\| xterm`
