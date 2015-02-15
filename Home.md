# 2. Getting Started
## 2.1. Simple Example
We create an empty window.
```Ruby
#!/usr/bin/ruby
require "gtk3"
win = Gtk::Window.new
win.signal_connect("destroy"){ Gtk.main_quit }
win.show_all
Gtk.main
```
`#!/usr/bin/ruby` this line indicates, this is a ruby file and must be run using specifed path which is
_/usr/bin/ruby_. We do not have to specify the first line, it only provides to run executable files with dot slash without specify command name. If we do not add the line, we should run the file with _ruby file_name.rb_

`win = Gtk::Window.new` creates an empty window.

`win.signal_connect("destroy"){ Gtk.main_quit }` ensures an safety way to close window. If we do not add the line the window still can be closed clicking icon _x_  however program's process will be alive.

`win.show_all` displays window.
`Gtk.main` runs the program untill `Gtk.main_quit` is called

## 2.2 Extendended Example
We add a button on window.



