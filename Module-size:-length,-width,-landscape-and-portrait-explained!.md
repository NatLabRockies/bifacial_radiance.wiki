You can obviously do whatever you want, but here is MY rule of thumb:

LENGTH > WIDTH, 

and,

makeModule x variable is expecting a Width value, and makemodule y variable is expecting a Length value for the module.

If you follow this, when you assing "portrait" or "landscape" orientation, things will run smoothly.


How to perform a Sanity check for your geometry:
-Make more than 1 module, so you know your row orientation, 
-Pass a 'PSX' (Panel spacing in X) value to makeModule and makeScene that is high (~0.5 meters?) so you can see the separation and outline of the modules well. 
-If it is a 2-up system, pass a gap-spacing that is also noticeable (~0.15 at least).
After doing this: once your 'oconv' is generated (after "makeOconv"), go to your cmd.exe window, navigate to the folder where you have your RadianceScene, and do an RVU sanity check:

>> Image of CMD and of RVU here>>

`'''checking if I can put in code''' ?`

