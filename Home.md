# Welcome to the Mavlink3DMap wiki!

This tool is a semi-simulator that communicates with Ardupilot-SITL via UDP and websockets to plot vehicles location and attitude in a 3D environment using famous [three.js](https://threejs.org/).

The word semi-simulation is used here because SITL runs all simulation calculations and physics related to vehicles. Mavlink3DMap plots vehicles location. However it plots it in another simulation where you can add objects with physics properties as the system uses [ammo.js](https://github.com/kripken/ammo.js/).


The tool can display multiple view ports, each one has a world camera besides all cameras attached to vehicles. so you can monitor from multiple views at the same time.

![3D View](https://github.com/HefnySco/Mavlink3DMap/raw/master/images/screen4.png)

It can also display multiple vehicles from multiple SITL's as long as they have different IDs

![3D View](https://github.com/HefnySco/Mavlink3DMap/raw/master/images/screen6.png)

Another important feature is the ability to use REAL MAPS and even 3D MAPS.

![Real 3D Mountain Views](https://github.com/HefnySco/Mavlink3DMap/raw/master/images/alp2.png)

