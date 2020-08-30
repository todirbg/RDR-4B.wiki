##  1. Understand the limitations

The OpenWXR plugin gets the weather info by “stealing” X-Plane frame buffer. The weather is read from an EFIS display placed in the 3D cockpit texture. The plugin overrides the EFIS controls to display only weather info. This means that you can not have both EFIS and OpenWXR in your plane! The plugin is suited only for planes that do not use EFIS.  In order to read the frame buffer correctly the plugin overrides the lighting of the EFIS so you can not use the “sim/cockpit2/switches/instrument_brightness_ratio” dataref and all connected to it for anything else.

##  2. Place the plugins in your plane plugin folder and the folder containing objects in your objects folder.
 Place sample OpenWXR.cfg in OpenWXR folder.
##  3. Place the EFIS map display in Plane Maker Panel: 3-D

Use EFIS – EFIS maps – map_t_HM.png and place it on some empty space on your panel. Connect it to bus 0.
![](https://github.com/todirbg/RDR-4B/blob/master/Pic/palnemaker_efis.png)
Save and run X-Plane. Load your plane with some bad weather, start it up, and open the radar 2D interface trough the menu entry. Switch on the radar. Take a snapshot of your panel(ctrl+alt+shift+space  default shortcut). Exit X-Plane.

## 4. Set up the OpenWXR.cfg file.
The file should be located in plugins/OpenWXR folder.
###  4.1. Set up the EFIS display position.

Open the generated panel_preview from cockpit_3D/-PANELS- with your favorite editing software(I used GIMP, but even Paint is OK). Find the coordinates of the lower left corner of the EFIS. Remember to think in X-Plane coordinates – 0.0 is the lower left corner so flipping the image upside down helps. 
![](https://github.com/todirbg/RDR-4B/blob/master/Pic/gimp_panel.png)

Add the coordinates to the OpenWXR.cfg file.

`efis/x = 798`

`efis/y = 481`

###  4.2. Find empty space for the RDR-4B screen.
The placement of the screen is controlled by the following lines in OpenWXR.cfg:

`# Panel texture 0 x 0 x 458 x 329`

`scr/0/x = 0 –where the lower left corner of the radar will be in panel.png texture.`

`scr/0/y = 0 `

`scr/0/w = 458 –size of the screen. Depends on how much you can spare.`

`scr/0/h = 329`

Be aware that in reality the area drawn by the plugin is larger. The radar is semi circle that bleeds from the sides.
![](https://github.com/todirbg/RDR-4B/blob/master/Pic/gimp_radar_frame.png)

###  4.3. Tell the 2D radar plugin where the display is drawn.
Open the file main.lua located in plugins/Radar/data/modules
At the bottom of it edit coordinates in the line 

`sasl.gl.getTargetTextureData(dis , 0, 0, 458 , 329)`

###  4.4. Test and get another snapshot for mapping the 3D display in Blender.
Start X-Plane and load your aircraft with bad weather. Now the 2D radar window should work and show you the weather. Test it and compare with what you can see on the x-plane map. If everything is OK point the antenna down to get a solid image on it and generate another panel_preview.

## 5. Edit and export objects from blender.
Ok you are ready and should already know how to do the rest.

![](https://github.com/todirbg/RDR-4B/blob/master/Pic/blender_display.png)

Incorporate the 3D radar in your project or use it as it is and just place it with plane maker.
For quick and dirty test there is a utility called offset calculator that can be used for manual adding of the display and click zones to your cockpit.obj. With the offsets from placing the 3D object in Planemaker and IDX and TRIS from your existing cockpit.obj it creates a file offset.txt from which you can copy directly to your existing cockpit.obj. Copy the line POINT_COUNTS from offset.txt and replace the one in cockpit.obj then copy everything down from that line and paste it on the bottom of your cockpit.obj. 
