#### Q: How do I set a background image / view an image?

Right click on the image, then choose Set or View. What will happen depends on the commands set (see the next three questions).  
Double clicking on an image will also call the Set command.

#### Q: How do I change the view / set command?

Open the Tools | Options menu item, or press ALT+P. Then change the command, and press OK.

#### Q: What do these options mean?

There are 2 tabs, _General_ and _Commands_. The first has 6 options (values between parentheses mark the keys in the configuration file):
* "Set command" (_set_command_) is used when Set is selected from the popup menu or an image is double clicked, and with the Random background option.
* "View command" (_view_command_) is used when View is selected from the popup menu.
* "Thumbnail size" (_thumb_size_) is the size (WxH) of the thumbnails.
* "Thumbnail columns" (_thumb_cols_) indicates the number of columns of thumbnails.
* "Use filename as label" (_filename_label_) is a boolean (valid values: TRUE / FALSE) that indicates whether the base name of the current file should be used as the label of created Blackbox menus.
* "Use filename as title" (_filename_title_) is a boolean (valid values: TRUE / FALSE) that indicates whether the base name of the current file should be used as the title of created Blackbox menus.

The second tab has a table for extra commands. These commands are shown on the right click context menus for the images. The right fields in the table are for the commands to execute. The left fields are optional, for the labels to show in the context menus. If absent the command itself is shown.

All commands have _%1_ replaced with the image filename. If there is no _%1_, the image filename will be appended to the command as before.  
See the [Blackbox](http://blackboxwm.sourceforge.net/) documentation for more information about the label and title of Blackbox menus.

Click [here](bbbm.cfg) for an example configuration file.

#### Q: What should I use for the set command?

It depends on your window manager:
* Blackbox: `bsetbg`
* Gnome 2: `gconftool-2 -t str -s /desktop/gnome/background/picture_filename`
* Gnome 3: `gsettings set org.gnome.desktop.background picture-uri "file://%1"`

#### Q: How do I remove an image?

Right click on the image, then choose Delete. Pressing the Delete button on the keyboard will not work.

#### Q: What do collection files look like?

A collection file is a plain text file with on the first line an image filename, on the second line that image's description, on the third line another image filename, etc. The last image description may be omitted; the description will equal the filename.

#### Q: What is the image description for?

The image description is shown in the statusbar when the mouse is over the image, but more importantly, this is the description you will see on the created Blackbox background submenu. Such a submenu will look like this:

> <pre>[submenu] (Backgrounds)
>  [exec] (description) {set_command filename}
>  [exec] (description) {set_command filename}</pre>

#### Q: How do I include such a submenu?

See the [Blackbox](http://blackboxwm.sourceforge.net/) documentation for more information.

#### Q: What's the use of the list of images?

You decide. I myself use it as input for a little script I wrote earlier to set a random background, but you can use it for anything.

#### Q: 10 extra commands is not enough for me. How do I add more?

This is a compile time option. To change it, edit _options.h_ in the _src_ directory. Change the value after _MAX_COMMANDS_ to whatever you need, and recompile bbbm.

The other compile time options can be changed this way too:
* _SET_COMMAND_ is the default Set command. It must be enclosed in double quotes.
* _VIEW_COMMAND_ is the default View command. It must be enclosed in double quotes.
* _THUMB_WIDTH_ is the default thumbnail width. It should be at least 1, and not be enclosed in double quotes.
* _THUMB_HEIGHT_ is the default thumbnail height. It should be at least 1, and not be enclosed in double quotes.
* _THUMB_COLS_ is the default number of columns of thumbnails. It should be at least 1, and not be enclosed in double quotes.
* _MAX_WIDTH_ is the maximum thumbnail width. The default setting is the screen width; do not make it larger. It should not be enclosed in double quotes.
* _MAX_HEIGHT_ is the maximum thumbnail height. The default setting is the screen height; do not make it larger. It should not be enclosed in double quotes.
* _MAX_COLS_ is the maximum number of columns of thumbnails. It should not be enclosed in double quotes.

#### Q: Why the rewrite in C?

At the time bbbm 0.1 was released, I was already thinking about rewriting it to C, but I had no valid reason; I would be doing it for the rewrite only.

When I was testing a Python version of bbbm 0.3 on my second test machine (Fedora Core 1), a very nasty and annoying bug appeared: after a few images were added, the menubar disappeared! I couldn't figure out why (it just lost its parent for no apparent reason), so I finally found the valid reason for the rewrite in C (which was a near exact port of the Python version; only this version DID work ;) ).