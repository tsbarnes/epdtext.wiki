# Creating Screens for ´epdtext´

Simply put, a *screen* is a Python module that implements a `Screen` class that inherits from `AbstractScreen`.

## AbstractScreen class

The `AbstractScreen` class is defined in `screens/__init__.py` and provides the basics of a *screen*. It provides the basic functions needed for a *screen*, as well as providing the all the needed functions for a screen **except** `reload`.

## Screen class

In your module, you need to define a class named `Screen`, which inherits from `AbstractScreen` and provides the `reload` function.