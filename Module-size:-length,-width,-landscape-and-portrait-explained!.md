You can obviously do whatever you want, but here is MY rule of thumb:

<p align='center'>LENGTH > WIDTH,  </p>

<p align='center'>and,  </p>

<p align='center'> makeModule x --> Width.      makeModule y --> Length  </p>



If you follow this, when you assigning "portrait" or "landscape" orientation, things will run smoothly.

 ![Length > Width      (and x = Width, y = Length)](https://github.com/NREL/bifacial_radiance/blob/Readme-and-Release-Updates/docs/images_wiki/sizingmodule.PNG)

**How to perform a Sanity check for your geometry:**
1. Use Gendaylit (not Gencumsky) so you can use Radiance's viewer RVU
2. Make more than 1 module, so you know your row orientation, 
3. If it is a 2-up system, pass a gap-spacing that is also noticeable (~0.15 at least).
4. Pass a 'PSX' (Panel spacing in X) value to makeModule and makeScene that is high (~0.5 meters?) so you can see the separation and outline of the modules well. 

After doing this: once your 'oconv' is generated (after "makeOconv"), go to your cmd.exe window, navigate to the folder where you have your RadianceScene, and do an RVU sanity check:

`rvu -vf views\front.vp -e .01 Demo_Test.oct`

![CMD.exe and RVU viewer](https://github.com/NREL/bifacial_radiance/blob/Readme-and-Release-Updates/docs/images_wiki/rvu_demosize_sanitycheck.PNG)


