When you create the Scene (makeScene line), bifacial_radiance defines the "sensors" or "linepoints" (linepts) that it will later query when you run the analysis.

![](https://github.com/NREL/bifacial_radiance/blob/Readme-and-Release-Updates/docs/images_wiki/pointingvectors_linepoints.PNG)

The way the Radiance sensors works, it is identifying a particular surface that should be queried for the incident irradiance. The linepoints establish a vector facing a direction, and whichever surface they encounter first they will query for irradiance. So it doesn’t matter how far or close they are from the module, as long as they intercept the desired surface. For the purpose of the rear-irradiance sensors, we are placing them very close to the module because we want to avoid the torque tube (if the simulation has one). The front ones we just place at a clearance high enough that they will definitely see the module below. Since this linepoints are just 'vectors', the separation on Z will not affect the outcome of the rtrace command or the irradiance output as long as you are querying the right surface (at the right location). 

Dwelving a bit more into the coordinates the linepoints are querying, location of the sensors depends on your setup:

1) Which module you are querying:
You can select which module you will get data from with ModWanted and RowWanted. By Default, ModWanted and Rowwanted are located at the middle of the array. So if you have a 3 modules x 3 rows setup, it will query module 2 in row 2. Yep it rounds up. A way to do sanity check of this is by looking at your Results folder, irr_Whatevertitle.csv file -- "

![](https://github.com/NREL/bifacial_radiance/blob/Readme-and-Release-Updates/docs/images_wiki/world_coordinates_facingEast.PNG)

2) Which azimuth your modules are facing. The linepoints will vary on X or Y depending on your module orientation (If facing south, X will equal 0 and Y will do the increasing. If facing East or West, X will vary, like in the first image I pasted in this email). If you notice in the previuos image exmaple, the modules are facing East, and the sampled points are going from -0.1 to 0.9. for this 1 m slope module.



Please note:: the surfaces are indexed starting on 0. 

