# Creating Screens for ´epdtext´

Simply put, a *screen* is a Python module that implements three functions: `print_to_display`, `handle_btn_press`, and `iterate_loop`.

## Display function

The `print_to_display` function takes no arguments, and should paint the e-paper display. If you're just displaying text, the `epd` module provides a `print_to_display` that takes a string and displays it on the e-paper display. For an example of how to use this, check out `screens/affirmations.py`.

The more complex method, with more freedom, is to use `get_epd()` from the `epd` module to get a reference to the display, and use the `display` method to paint a PIL Image to the display. For an example of this, check out `screens/uptime.py`.

## Button handler function

The `handle_btn_press` function takes one argument, the number of the button pressed. Only `1` and `2` should be received as arguments, since the other buttons are handled by `epdtext` itself (as the *previous screen* and *next screen* buttons). You can perform whatever action you want in this function, but avoid redrawing the display, as it will be overwritten by `print_to_display` anyway.

The default *screens* use `1` as the reload button, causing an immediate redrawing of the *screen* to the display. For an example, see any of the default *screens* in the `screens` directory.

## Loop iterator

The `iterate_loop` function takes no arguments and runs once per second, even when the screen isn't active. Use this for things like fetching things from the web to cache, doing large calculations, etc. If you don't have anything you want to do in the loop, just use this:

```python
def iterate_loop():
    pass
```