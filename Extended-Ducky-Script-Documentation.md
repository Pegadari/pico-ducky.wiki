# Extended Ducky Script Documentation
This is a specification document for every function and command in Extended Ducky Script.

<a name="#table-of-contents"></a>
## Table of Contents
* [Table of Contents](##table-of-contents)
* [Functions](##functions)
  - [Legend](#legend)
  - [DEFAULT_CURSOR_SENSITIVITY](#default_cursor_sensitivity)
  - [DEFAULT_DELAY](#default_delay)
  - [DEFAULT_INVERT_SCROLL_DIRECTION](#default_invert_scroll_direction)
  - [DEFAULT_SCROLL_SENSITIVITY](#default_scroll_sensitivity)
  - [DEFAULTDELAY](#defaultdelay)
  - [DELAY](#delay)
  - [HOLD](#hold)
  - [IMPORT](#import)
  - [LED](#led)
  - [POINT](#point)
  - [PRINT](#print)
  - [RELEASE](#release)
  - [REM](#rem)
  - [REPEAT](#repeat)
  - [STRING](#string)
  - [TRACK](#track)
* [Keycodes](##keycodes)
* [Definitions](##definitions)


<a name="#functions"></a>
## Functions

<a name="legend"></a>
**Legend:**<br>
**«function_name»** _«argument_name»_ .............................. function accepts an argument<br>
**«function_name»** [_«argument_name»_] ........................... function accepts optional arguments<br>
**«function_name»** _«argument_name»:«date_type»_ ........ function accepts an argument only of the specified type<br>
**«function_name»** _*«argument_name»_ ............................ function accepts any number of arguments of the same type

<a name="default_cursor_sensitivity"></a>
**DEFAULT_CURSOR_SENSITIVITY** _scalar_
> ... Can be negative.

<a name="default_delay"></a>
**DEFAULT_DELAY** _milliseconds_
> ...

<a name="default_invert_scroll_direction"></a>
**DEFAULT_INVERT_SCROLL_DIRECTION** _boolean_
> ... Only accepts `TRUE` or `FALSE`.

<a name="default_scroll_sensitivity"></a>
**DEFAULT_SCROLL_SENSITIVITY** _scalar_
> ... Can be negative.

<a name="defaultdelay"></a>
**DEFAULTDELAY** _milliseconds_
> ...

<a name="delay"></a>
**DELAY** _milliseconds_
> Pauses the payload for specified number of milliseconds. DELAY is affected by [DEFAULT_DELAY and DEFAULDELAY](#default_delay), where the two delays are compounded.

<a name="hold"></a>
**HOLD** _*keys_
> Presses, but does not release, each key in the order they are specified. Keys are separated by a space. Similar to [RELEASE](#release).

<a name="import"></a>
**IMPORT** _path_
> Suspends execution of the calling payload and executes the target payload located at _path_. A new set of default settings will be applied to the target payload. Once the target payload terminates, the calling payload will be resumed with its settings restored. <p></p>
> IMPORT is layerable (a target payload can IMPORT another payload), however each layer is kept in memory. Highly excessive layering may fill the memory and crash the Rubber Ducky. IMPORT can be used recursively, but this is **strong discouraged** as there is no way to escape. The recursion can only be terminated if the Rubbery Ducky is removed from the host device or the Rubber Ducky's memory limit is exceeded (this may take some time).

<a name="led"></a>
**LED** [_status_]
> If no status is specified, the built-in LED on the board will be toggled. If _status_ is specifies, the LED is set to that status. _status_ can only be `ON` or `OFF`.

<a name="point"></a>
**POINT** _x_ _y_
> Sets the mouse position to _x_ pixels horizontally (right is positive) and _y_ pixels vertically (down is positive). The top left corner is `0 0`. POINT is affected by [DEFAULT_CURSOR_SENSITIVITY](#default_cursor_sensitivity) and is similar to [TRACK](#track). <p></p>
> If the post-processed mouse positions are outside the bounds of the screen, they will be rounded to the nearest acceptable value (ie. on a 600x400 screen, `-20 500` is rounded to `0 400`.

<a name="print"></a>
**PRINT** [_text_]
> Outputs `[SCRIPT]:` to the terminal and appends _text_. _text_ is [auto-escaped](#auto-escaped)

<a name="release"></a>
**RELEASE** _*keys_
> If the first (or only) key is `ALL`: Release all keyboard keys and mouse buttons.
> Else if the first (or only) key is `KEYBOARD`: Release all keyboard keys.
> Else if the first (or only) key is `MOUSE`: Release all mouse buttons.
> Else: Releases each key in the order they are specified. Keys are separated by a space. Similar to [HOLD](#hold).

<a name="rem"></a>
**REM** [_comment_]
> Has no effect on the outcome of payload, however excessive comments may increase the execution time of the payload. REM is not affected by [DEFAULT_DELAY or DEFAULDELAY](#default_delay).

<a name="repeat"></a>
**REPEAT** _integer_
> Repeats the previous line the specified number of times. This results in the previous line being run _integer_ + 1 times.

<a name="string"></a>
**STRING** [_text_]
> Types _text_, ensuring to auto-shift when required. STRING can accept a single or multiple characters. _text_ is [auto-escaped](#auto-escaped).

<a name="track"></a>
**TRACK** _x_ _y_
> Moves the mouse by _x_ pixels horizontally (right is positive) and _y_ pixels vertically (down is positive). Negative values are accepted. TRACK is affected by [DEFAULT_CURSOR_SENSITIVITY](#default_cursor_sensitivity) and is similar to [POINT](#point). <p></p>
> If the post-processed mouse positions are outside the bounds of the screen, they will be rounded to the nearest acceptable value (ie. on a 600x400 screen, `-700 500` will result in the cursor position being `0 400`.


<a name="#keycodes"></a>
## Keycodes
Extended Ducky Script, and Ducky Script in general, use some shortened keycodes from the imported [adafruit_hid.keycode Keycode library](https://circuitpython.readthedocs.io/projects/hid/en/latest/_modules/adafruit_hid/keycode.html). These shortened keycodes are identified in __________.

**Character Keys**
It is recommended that any key in this section is typed instead using [STRING](#string).
```
A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z
TAB
SPACEBAR
LEFT_BRACKET
RIGHT_BRACKET
SEMICOLON
QUOTE
COMMA
POUND
GRAVE_ACCENT

ONE, KEYPAD_ONE
TWO, KEYPAD_TWO
THREE, KEYPAD_THREE
FOUR, KEYPAD_FOUR
FIVE, KEYPAD_FIVE
SIX, KEYPAD_SIX
SEVEN, KEYPAD_SEVEN
EIGHT, KEYPAD_EIGHT
NINE, KEYPAD_NINE
ZERO, KEYPAD_ZERO
ENTER, KEYPAD_ENTER
MINUS, KEYPAD_MINUS
EQUALS, KEYPAD_EQUALS
BACKSLASH, KEYPAD_BACKSLASH
FORWARD_SLASH, KEYPAD_FORWARD_SLASH
PERIOD, KEYPAD_PERIOD

KEYPAD_ASTERISK
KEYPAD_PLUS

SPACE = SPACEBAR
RETURN = ENTER
```
<br>

**Action Keys**
```
ESCAPE
BACKSPACE
DELETE
INSERT
PAUSE
HOME
END
PAGE_UP
PAGE_DOWN

RIGHT_ARROW
LEFT_ARROW
DOWN_ARROW
UP_ARROW

CAPS_LOCK
SCROLL_LOCK
KEYPAD_NUMLOCK
PRINT_SCREEN

F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12
F13, F14, F15, F16, F17, F18, F19, F20, F21, F22, F23, F24

PAGEUP = PAGE_UP
PAGEDOWN = PAGE_DOWN

DOWNARROW = DOWN_ARROW, DOWN = DOWN_ARROW
LEFTARROW = LEFT_ARROW, LEFT = LEFT_ARROW
RIGHTARROW = RIGHT_ARROW, RIGHT = RIGHT_ARROW
UPARROW = UP_ARROW, UP = UP_ARROW

CAPSLOCK = CAPS_LOCK
SCROLLLOCK = SCROLL_LOCK
NUMLOCK = KEYPAD_NUMLOCK
PRINTSCREEN = PRINT_SCREEN
```
<br>

**Modifier Keys**
```
LEFT_CONTROL, RIGHT_CONTROL
LEFT_SHIFT, RIGHT_SHIFT
LEFT_ALT, RIGHT_ALT
LEFT_GUI, RIGHT_GUI
APPLICATION
POWER

CONTROL = LEFT_CONTROL
SHIFT = LEFT_SHIFT
ALT = LEFT_ALT, OPTION = ALT
GUI = LEFT_GUI, WINDOWS = GUI, COMMAND = GUI
```




<a name="#definitions"></a>
## Definitions
<a name="auto-escaped"></a>
**auto-escaped:** the argument is defined from after the initial trailing space to before the new line character(s). This permits spaces in the argument and does not require any character escaping.
