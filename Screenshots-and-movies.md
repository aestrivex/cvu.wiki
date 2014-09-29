## Screenshots

## Movies

Making movies is a semi-experimental feature in CVU. It will only work on linux systems with ffmpeg installed, though we may investigate implementations on other platforms in the future (additionally, it will only work on systems using the X11 display server rather than Mir or Wayland). Moreover, we have observed some differences in movie quality depending on the hardware. We have not tested this functionality on a wide range of hardware -- however, we suspect it has to do with the graphics card/driver.


The options available for making movies are described as follows:

![](http://techhouse.org/~nietzsche/cvu/cvu_io_2.png)

######Framerate
The number of frames per second of the resulting movie

######Bitrate
The number of kilobytes per second used to encode the movie. Using higher values will cause the movie to be recorded at a higher quality and also to take up more disk space.