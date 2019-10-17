We often get asked what we will include in the next versions. So far, bifacial_radiance has had good success in the validation projects we've done with measured data, and this part of the work will continue, and for the most part the software provides everything we need to do these simulations -- from irradiance calculation, to obtain shading factors and electrical mismatch-- but more bells-and-whistles can still be added. 

Here is a non-encompassing list of wish-list, github issues and some thoughts of where we will take this software. If you have specific things that you wish to be added we always accept new ideas.

Bifacial Radiance Wish List:
<ul>
<li>Daily/Monthly albedo options / workflow. This is doable as it is now, you have to recreate the simulation each hourly step, but it'd be good to include a Journal to show this or an internal function that handles all of this.
</li><li>Implement clean up of results before saving CSVs (function to clean available but user must call it afterwards).
</li><li>PVMismatch option on GUI
</li><li>Easier scan function for full module irradiance distribution, not just slope. (Journals in Docs\ show how to hack this)
</li><li>Glass surface for modules to evaluate fresnel losses.
</li><li>Function to add new materials to ground/rad
</li><li>Modifiable distance of the sensors from surface. (Journals in Docs\ show how to hack this)
</li><li>HDR to PNG to display images on journals without the viewer? Viewer option shown in journals.
</li><li>Different number of sensors for Front and Back Scan
</li><li>multiple sceneObjs WITH tracking. This works for hourly simulations at the moment ~ Journal shows how to do "tracking" with the hourly simulations.
</li><li>Clean-up scene definitions on the object-oriented-programming ~ approx 4 of them on trackerdict
</li><li>Modifiable module thickness
</li><li>Frames
</li><li>More racking options
</li><li>Streamline irradiance results as input to SAM
</li><li>Streamline or document how to use irradiance results as input to PVSyst
</li><li>Full spectral raytraces (see Lo et al. “New integrated simulation tool for the optimum design of bifacial solar panel with reflectors on a specific site” 2015)
</li>
</ul>
