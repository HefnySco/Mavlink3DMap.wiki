using [three-geo](https://github.com/w3reality/three-geo) library and with some changes SITL can fly using real terrain in 3D. It does not matter if SITL make use of terrain data or not in both cases Mavlink3DMap will display the correct relative position.

![Real 3D Mountain Views](https://github.com/HefnySco/Mavlink3DMap/raw/master/images/alp2.png)

you need to use [js_3dRealBlank.js](https://github.com/HefnySco/Mavlink3DMap/blob/master/static/js/scenes/js_3dRealBlank.js)
 for more info use [http://127.0.0.1:9080/index_4w3dReal.html](http://127.0.0.1:9080/index_4w3dReal.html)

**IMPORTANT:**
you need to edit location in:

`const terrain = await tgeo.getTerrainRgb`