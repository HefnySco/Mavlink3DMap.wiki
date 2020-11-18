Welcome to the Mavlink3DMap wiki!

This tool is a semi-simulator that communicates with Ardupilot-SITL via UDP and websockets to plot vehicles location and attitude in a 3D environment using famous [three.js](https://threejs.org/).

The word semi-simulation is used here because SITL runs all simulation calculations and physics related to vehicles. Mavlink3DMap plots vehicles location. However it plots it in another simulation where you can add objects with physics properties as the system uses [ammo.js](https://github.com/kripken/ammo.js/).
