# Command line client

`epdtext` provides a CLI interface to control the *screens*. It can be found in `cli.py` and the available commands are as follows:

* `previous` or `button0` - switches to the previous *screen*
* `next` or `button3` - switches to the next *screen*
* `reload` - forces redraw of the display
* `button1` - perform the action that Key 2 would normally perform
* `button2` - perform the action that key 3 would normally perform
* `screen` - switches to the specified *screen*
  * takes one argument, the name of the *screen*
* `add_screen` - loads a Python module as a *screen*
  * takes one argument, the name of the module to load
* `remove_screen` - removes an existing screen from the queue
  * takes one argument, the name of the *screen* to remove
