When you create the Scene (makeScene line), bifacial_radiance defines the "sensors" or "linepoints" (linepts) that it will later query when you run the analysis. The coordinates of the RadianceObject generated are always the same: Y is North, X is East, and the sky is located on Z positive (Z=0 is ground). Location of the sensors depends on your setup:

1) Which module you are querying:
You can select which module you will get data from with ModWanted nad RowWanted. By Default, ModWanted and Rowwanted are located at the middle of the array. So if you have a 20 modules x 7 rows setup, it will query module 10 in row 4. Yep it rounds up. A way to do sanity check of this is by looking at your Results folder, irr_Whatevertitle.csv file -- "

<image here>

The surfaces in Radiance are indexed starting on 0. So 

1) Where is the module(s) facing (East, West, South surface azimuth)?
IF the modules are facing East, for example
2)

TBC.