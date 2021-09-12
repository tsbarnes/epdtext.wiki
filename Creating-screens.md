# Creating Screens for ´epdtext´

Simply put, a *screen* is a Python module that implements a `Screen` class that inherits from `AbstractScreen`.

## AbstractScreen class

The `AbstractScreen` class is defined in `screens/__init__.py` and provides the basics of a *screen*. It provides the basic functions needed for a *screen*, as well as providing the all the needed functions for a screen **except** `reload` and `handle_btn_press`.

## Screen class

In your module, you need to define a class named `Screen`, which inherits from `AbstractScreen` and provides the `reload` method.

The `reload` method should draw to `self.image`, which is a monochrome PIL image that will be pushed to the e-paper display. You need to draw to this image instead of directly to the screen, both for performance reasons and so you don't overwrite anything while another *screen* is active.

The `handle_btn_press` method, as the name implies, handles the button presses from the e-paper display. Only KEY2 and KEY3 are sent to the `Screen` class however, as KEY1 and KEY4 are reserved for switching *screens*. It's recommended that button 1 (KEY2) be used to force a redraw of the display. You can accomplish this with this code:

```python
class Screen(AbstractScreen):
    def handle_btn_press(self, button_number=1):
        if button_number == 1:
            self.reload()
        elif button_number == 2:
            pass
```
