<h1 align="center">CTkMessagebox</h1>

<h3 align="center">A modern and fully customizable messagebox for CustomTkinter - a must-have extension pack!</h3>

<div align="center">

<a href="https://creativecommons.org/publicdomain/zero/1.0/">![License](https://img.shields.io/badge/License-CC0_1.0-blue)</a>
<a href="https://github.com/sirthegamercoder/CTkMessagebox/archive/refs/heads/main.zip">![Download](https://img.shields.io/badge/Source_Code-Download-blue)</a>
![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue)
</div>

<h2 align="center">About this Fork</h2>

This is a rewritten fork (by [sirthegamercoder](https://github.com/sirthegamercoder)), this fork is based on the original repository, where this fork rewrites the logic and fixes various bugs.
<br>

<h2 align="center">Features</h2>

- Customize all elements inside the messagebox
- Add custom icons or images
- Add multiple options according to your wish (up to 3)
- No ugly-looking header or borders
- Comes with **5 default icons**
- Spawns at center of the screen/app
- Draggable window
- Fade-in/Fade-out window effect
- Full keyboard navigation (Escape / Left / Right / Enter)

<h2 align="center">Requirements</h2>

- Python 3.9+
- [`customtkinter`](https://github.com/TomSchimansky/CustomTkinter)
- [`Pillow`](https://python-pillow.org/)

Both dependencies are installed automatically when you install via `pip` (see below).

<h2 align="center">Installation</h2>

<div align="center">

```
pip install CTkMessagebox@git+https://github.com/sirthegamercoder/CTkMessagebox
```

[<img alt="GitHub repo size" src="https://img.shields.io/github/repo-size/sirthegamercoder/CTkMessagebox?&color=green&label=Source%20Code&logo=Python&logoColor=yellow&style=for-the-badge" width="300">](https://github.com/sirthegamercoder/CTkMessagebox/archive/refs/heads/main.zip)

</div>

<h2 align="center">How it looks</h2>

<div align="center">

![Screenshot](https://user-images.githubusercontent.com/89206401/221258593-75058878-b598-40c3-828a-1d44a6cefb73.jpg)

</div>

<h2 align="center">Example</h2>

```python
from CTkMessagebox import CTkMessagebox
import customtkinter

def show_info():
    # Default messagebox for showing some information
    CTkMessagebox(title="Info", message="This is a CTkMessagebox!").get()

def show_checkmark():
    # Show some positive message with the checkmark icon
    CTkMessagebox(message="CTkMessagebox is successfully installed.",
                  icon="check", option_1="Thanks").get()

def show_error():
    # Show some error message
    CTkMessagebox(title="Error", message="Something went wrong!!!",
                  icon="cancel").get()

def show_warning():
    # Show some retry/cancel warnings
    msg = CTkMessagebox(title="Warning Message!", message="Unable to connect!",
                        icon="warning", option_1="Cancel", option_2="Retry")

    if msg.get() == "Retry":
        show_warning()

def ask_question():
    # Get yes/no answers
    msg = CTkMessagebox(title="Exit?", message="Do you want to close the program?",
                        icon="question", option_1="Cancel", option_2="No", option_3="Yes")
    response = msg.get()

    if response == "Yes":
        app.destroy()
    else:
        print("Click 'Yes' to exit!")

app = customtkinter.CTk()
app.rowconfigure((0, 1, 2, 3, 4, 5), weight=1)
app.columnconfigure(0, weight=1)
app.minsize(200, 250)

customtkinter.CTkLabel(app, text="CTk Messagebox Examples").grid(padx=20)
customtkinter.CTkButton(app, text="Check CTkMessagebox", command=show_checkmark).grid(padx=20, pady=10, sticky="news")
customtkinter.CTkButton(app, text="Show Info", command=show_info).grid(padx=20, pady=10, sticky="news")
customtkinter.CTkButton(app, text="Show Error", command=show_error).grid(padx=20, pady=10, sticky="news")
customtkinter.CTkButton(app, text="Show Warning", command=show_warning).grid(padx=20, pady=10, sticky="news")
customtkinter.CTkButton(app, text="Ask Question", command=ask_question).grid(padx=20, pady=(10, 20), sticky="news")

app.mainloop()
```

> **Always call `.get()`** if you need the user's answer. It blocks until the dialog is dismissed and returns the text of the button that was clicked (or `None` for Escape / the close button).

<h2 align="center">Keyboard</h2>

| Key              | Action                                                                |
| ---------------- | --------------------------------------------------------------------- |
| `Escape`         | Dismiss the dialog or else returns `None`                             |
| `Left` / `Right` | Move focus between option buttons                                     |
| `Enter`          | Activate the focused option (or the single button if only one exists) |

Use `initial_focus=1`, `2`, or `3` to pre-select a button when the dialog opens.

<h2 align="center">Options</h2>

### Required

| Parameter     | Description                                         |
| ------------- | --------------------------------------------------- |
| **_title_**   | title of the messagebox                             |
| **_message_** | main message of the messagebox, shown at the center |

### Content & layout

| Parameter       | Description                                                                                                                                            |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **_option_1_**  | text on the first button (default `"OK"`)                                                                                                              |
| **_option_2_**  | text on the second button                                                                                                                              |
| **_option_3_**  | text on the third button                                                                                                                               |
| _options_       | pass a list of up to 3 option labels, **in display order**; raises `ValueError` if longer                                                              |
| **_icon_**      | `"check"`, `"cancel"`, `"info"`, `"question"`, `"warning"`, a file path, or `None` to disable. Invalid paths silently render no icon. Default `"info"` |
| _icon_size_     | manually set the icon size as a `(width, height)` tuple                                                                                                |
| _font_          | font of the messagebox text (`CTkFont` or a `(family, size)` tuple)                                                                                    |
| _wraplength_    | text wrapping length in pixels                                                                                                                         |
| _justify_       | button alignment: `"left"`, `"center"`, or `"right"` (message text is always left-aligned)                                                             |
| _button_width_  | width of the buttons in px (default: `width / 4`)                                                                                                      |
| _button_height_ | height of the buttons in px (default: `28`)                                                                                                            |

### Appearance

| Parameter             | Description                                                                                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| _fg_color_            | foreground color of the messagebox (middle portion)                                                                                                          |
| _bg_color_            | background color of the messagebox                                                                                                                           |
| _border_width_        | border width around the main frame (default `1`, clamped to `[0, 5]`)                                                                                        |
| _border_color_        | color of the frame border                                                                                                                                    |
| _button_color_        | color of the buttons (single string or a tuple of 3 for per-button colors)                                                                                   |
| _button_text_color_   | color of the button text                                                                                                                                     |
| _button_hover_color_  | hover color of the buttons                                                                                                                                   |
| _text_color_          | color of the message text                                                                                                                                    |
| _title_color_         | color of the title text                                                                                                                                      |
| _corner_radius_       | corner roundness of the messagebox window (clamped to `[0, 30]`; forced to `0` on Linux)                                                                     |
| _cancel_button_       | `"circle"`, `"cross"`, or `"none"` (string) — pick the close-button style, or omit it entirely with `"none"`. Omit the parameter to use the platform default |
| _cancel_button_color_ | color of the close button; set to `"transparent"` to make it invisible-but-clickable (use `cancel_button="none"` to remove it)                               |

### Behavior

| Parameter          | Description                                                                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| _master_           | parent window (optional); the box spawns at the center of the parent, or of the screen if omitted                                                    |
| _width_            | width of the window in px (default `400`, minimum `250`)                                                                                             |
| _height_           | height of the window in px (default `200`, minimum `150`)                                                                                            |
| _header_           | keep the OS title bar instead of using `overrideredirect` (bool). In this mode the custom in-window close button is hidden — use the OS close button |
| _topmost_          | keep the dialog above all other windows (default `True`). When `False`, the dialog is made transient to the master instead                           |
| _sound_            | play the system bell when the dialog opens (bool)                                                                                                    |
| _initial_focus_    | pre-select a button by index (`1`, `2`, or `3`)                                                                                                      |
| _fade_in_duration_ | total fade-in/fade-out duration in **milliseconds**; `0` disables (default `0`)                                                                      |

<h2 align="center">Icons</h2>

**Default icons:** `check`, `cancel`, `info`, `question`, `warning`

<div align="center">

| Parameters             | Description                                                                       |
| ---------------------- | --------------------------------------------------------------------------------- |
| _master_               | set parent window (optional), the box will spawn at center of the parent window   |
| _width_                | width of the window in px (optional)                                              |
| _height_               | height of the window in px (optional)                                             |
| _fg_color_             | forground color of the messagebox [middle portion]                                |
| _bg_color_             | background color of the messagebox                                                |
| **_title_**            | title of the messagebox                                                           |
| **_message_**          | main message of the messagebox which will be shown at the center                  |
| **_option_1_**         | the text on the first button [Default is 'OK']                                    |
| **_option_2_**         | the text on the second button                                                     |
| **_option_3_**         | the text on the last button                                                       |
| _options_              | directly pass a list containing the options in order                              |
| _button_color_         | color of the buttons                                                              |
| _text_color_           | color of the message-text                                                         |
| _title_color_          | color of the title-text                                                           |
| _button_text_color_    | color of the button-text                                                          |
| _button_hover_color_   | hover color of the buttons                                                        |
| _button_width_         | width of the buttons in px                                                        |
| _button_height_        | height of the buttons in px                                                       |
| _border_width_         | width of the border around the main frame [Default is 1]                          |
| _border_color_         | color of the frame border                                                         |
| _cancel_button_        | define the cancel button type: **circle, cross or None**                          |
| _cancel_button_color_  | color of the **close** button, **set it to 'transparent' if you want to hide it** |
| **_icon_**             | icon that will be shown in the messagebox [Default is the 'info' icon]            |
| _icon_size_            | define the size of the icon image manually (tuple)                                |
| _corner_radius_        | corner roundness of the messagebox window [**not applicable in linux**]           |
| _font_                 | font of the messagebox text (tuple)                                               |
| _header_               | add the original header back if you don't like **overrideredirect** (bool)        |
| _topmost_              | disable the topmost window outside the app (bool)                                 |
| _sound_                | enable the system bell sound when the window popups (bool)                        |
| _justify_              | position the buttons to center/right/left                                         |
| _wraplength_           | change the text wrapping length                                                   |
| _initial_focus_        | select an option by default when `Enter` key is pressed                           |
| **_fade_in_duration_** | enable a fade-in and fade-out animation (int, default is 0)                       |

</div>

<br>

<h2 align="center"> Icons </h2>

<div align="center">

**Default icons:**

![icons](https://user-images.githubusercontent.com/89206401/221258403-aafea575-856e-4f4e-b3af-f995785c9879.png)

(_These icons are created using Paint.NET, free to use!_)

**For custom images, just use `icon="image_path.png"`**

<h2 align="center">Platform notes</h2>

- **Linux:** Window corner rounding is disabled (`corner_radius` is forced to `0`), and window transparency reverts to `#000001`, which may appear as a small black rectangle depending on the window manager you’re using.
- **macOS:** The close button uses the `"circle"` style by default.
- **Windows:** The close button uses the `"cross"` style by default and uses the system’s built-in transparency handling.

## That's all!

</div>
