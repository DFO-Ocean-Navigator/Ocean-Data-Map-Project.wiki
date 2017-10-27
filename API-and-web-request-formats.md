**IMPORTANT** we do NOT guarantee this api will stay stable! In fact, We plan to change it without notice. This page is just to help the developers document and debug problems. When a stable API exists we will add documentation on it. 


when a request such as
`http://navigator.oceansdata.ca/tiles/EPSG:3857/giops_forecast/votemper/0/0/-5,30/4/5/5.png`
is made the format is.
`'stie/tiles/<string:projection>/<string:dataset>/<string:variable>/<int:time>/<string:depth>/<string:scale>/<int:zoom>/<int:x>/<int:y>.png'`

`x` and `y` are tile positions on the map where 0,0 is the origin and 1,0 is one tile width in the x-direction. 
This also corresponds to the file cache address. 