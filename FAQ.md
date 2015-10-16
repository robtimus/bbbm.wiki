#### Q: How do I set a background image?

Right click on the image, then choose `Set`. Alternatively, double click on an image.  
Using `Tools` | `Random Background` you can also set a random image as the background image.

Note that these will call the background set command. It is up to this command to actually set the background.

#### Q: How do I change the set command?

Select `Tools` | `Options`. Then change the background set command, and press OK.  
See [What Should I use for the set command?](#q-what-should-i-use-for-the-set-command) for possible commands.

#### Q: What do these options mean?

There are 2 tabs, `General` and `Commands`. The first has 5 options:
* `Set command` is used when `Set` is selected from the popup menu or an image is double clicked, and with the random background option.
* `Thumbnail size` is the size (WxH) of the thumbnails shown in the main screen.
* `Thumbnail columns` indicates the number of columns of thumbnails in the main screen.
* `Use filename as label` indicates whether or not the base name of the current collection file should be used as the label of created Blackbox menus.
* `Use filename as title` indicates whether or not the base name of the current collection file should be used as the title of created Blackbox menus.

The second tab has a table for extra commands. These commands are shown on the right click context menus for the images. The right fields in the table are for the commands to execute. The left fields are optional, for the labels to show in the context menus. If absent the command itself is shown. To add a command, just click on the add button (+). To remove an existing command, just click on the delete button behind the command (trash can).

All commands (including the background set command) have `%1` replaced with the image filename. If there is no `%1`, the image filename will be appended to the command (enclosed in double quotes to support long filenames).  
See the [Blackbox](http://blackboxwm.sourceforge.net/) documentation for more information about the label and title of Blackbox menus.

#### Q: What should I use for the set command?

It depends on your window manager:
* Blackbox: `bsetbg`
* Gnome 2: `gconftool-2 -t str -s /desktop/gnome/background/picture_filename`
* Gnome 3: `gsettings set org.gnome.desktop.background picture-uri "file://%1"`

#### Q: How do I add images?

* Select `Edit` | `Add Images` to select one or more images to add.
* Select `Edit` | `Add Directory` to select a directory. All images from this directory will be added.
* Select `Edit` | `Add Collections` to select one or more bbbm collection files.
* Select `Edit` | `Add Image Lists` to select one or more image lists, with one image file per line.
* Right click on an image and select `Insert Images` to select one or more images to import. These images will be inserted after the selected image.

Except when adding collections, the added images will have their full filenames as description.

#### Q: How do I reorder the images?

There are three possibilities:
* Select `Edit` | `Sort on Filename` to sort all images on filename. This will be the full filename, including path.
* Select `Edit` | `Sort on Description` to sort all images on description.
* Right click on any images, select `Move Back` or `Move Forward` and enter the number of positions to move back or forward.

I'm thinking about allowing reordering through drag/drop functionality. If you can give me technical hints just let me know.

#### Q: How do I remove an image?

Right click on the image, then choose `Delete`. Pressing the Delete button on the keyboard will not work.

#### Q: What do collection files look like?

A collection file is a plain text file with on the first line an image filename, on the second line that image's description, on the third line another image filename, etc. The last image description may be omitted; the description will equal the filename.

#### Q: What is the image description for?

The image description is shown in the status bar when the mouse is over the image, but more importantly, this is the description you will see on the created Blackbox background sub menu. Such a sub menu will look like this:

> <pre>[submenu] (Backgrounds)
>  [exec] (description) {set_command filename}
>  [exec] (description) {set_command filename}</pre>

#### Q: How do I include such a sub menu?

See the [Blackbox](http://blackboxwm.sourceforge.net/) documentation for more information.

#### Q: What's the use of the list of images?

You decide. I myself use it as input for a little script I wrote earlier to set a random background, but you can use it for anything.

#### Q: Why use XML for configuration?

Before bbbm 0.8, there was only a fixed number of possible commands. That meant that when reading the configuration, I could check if the keys were one of the expected command keys. The dynamic number of commands introduced in bbbm 0.8 made this approach difficult. XML can more easily express lists of unspecified lengths, which made it a better choice for the bbbm confguration.

#### Q: How does the configuration migration tool work?

Just run `tools/migrate.py` from the unpacked .tar.gz file and it will convert the existing bbbm configuration file `~/.bbbm/bbbm.cfg` into new bbbm configuration file `~/.bbbm/bbbm.xml`. (The existing configuration file will not be removed.) It's possible to change the input and/or output files; run `tools/migrate.py -h` to see the possibilities.

#### Q: Why allow a different configuration file?

Using the `-c <config_file>` option you can specify a specific configuration file for bbbm. This can be used to use bbbm on systems with multiple window managers, each with its own background set command.

Alternatively a custom background set command can identity the current window manager and determine which command to use to set the background. You'd need to write such a command yourself though.

#### Q: Why the rewrite in C after bbbm 0.2?

At the time bbbm 0.1 was released, I was already thinking about rewriting it to C, but I had no valid reason; I would be doing it for the rewrite only.

When I was testing a Python version of bbbm 0.3 on my second test machine (Fedora Core 1), a very nasty and annoying bug appeared: after a few images were added, the menubar disappeared! I couldn't figure out why (it just lost its parent for no apparent reason), so I finally found the valid reason for the rewrite in C (which was a near exact port of the Python version; only this version DID work ;) ).