= Introduction =

The idea is to describe and to store into a C-structure the main characterics of a device :

How to init them ?
How to start them ?
How to stop them ?
What they do when receiving some chars (which are used to call a remote function) ?

= Create a new DeviceDescriptor =

== Creates the files ==

The files xxxDevice must be created under the subdirectory device/xxx where xxx is the name of the device (Ex : airConditioning)