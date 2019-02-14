You can obviously do whatever you want, but here is MY rule of thumb:

LENGTH > WIDTH, 

and,

makeModule x variable is expecting a Width value, and makemodule y variable is expecting a Length value for the module.

If you follow this, when you assing "portrait" or "landscape" orientation, things will run smoothly.


How to perform a Sanity check for your geometry:
-Make more than 1 module, so you know your row orientation, 
-Use Gendaylit (not Gencumsky) so you can use Radiance's viewer RVU
-Pass a 'PSX' (Panel spacing in X) value to makeModule and makeScene that is high (~0.5 meters?) so you can see the separation and outline of the modules well. 
-If it is a 2-up system, pass a gap-spacing that is also noticeable (~0.15 at least).
After doing this: once your 'oconv' is generated (after "makeOconv"), go to your cmd.exe window, navigate to the folder where you have your RadianceScene, and do an RVU sanity check:

rvu -vf views\front.vp -e .01 Demo_Test.oct


This was created with:
module_length = 2.0  
module_width = 1.0
orientation='portrait' 
demo.makeModule(name=module_type,x=module_width,y=module_length,bifi=1,orientation=orientation,
