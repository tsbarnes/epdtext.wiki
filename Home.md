# Getting started with epdtext

epdtext is a simple display manager app for the [WaveShare 2.7in e-Paper HAT](https://www.waveshare.com/2.7inch-e-paper-hat.htm)

The app provides a number of screens that can be displayed on the e-paper HAT, and allows switching between them with the builtin buttons.

The framework is extensible, so you can write your own screens as well, each screen is a Python module providing the `handle_btn_press`, `print_to_display`, and `iterate_loop` functions.

There's also a message queue interface to control the screen remotely. (example command line client available)