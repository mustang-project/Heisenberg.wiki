About ds9 region files: If you want to load an image with a region file
you have saved use this command in the command line:

ds9 image.fits -regions load regionfile.reg

When you save the file. From the top menu: 'regions' then 'save regions'.
Make sure you save the region file with the file extension .reg or ds9
won't be able to read it in. Also select ds9 for the format and image from
the dropdown menu when you save. As shown in the screenshot
Image_coordinates.png . This ensures the masker I have made will
understand.

Alternatively save with whatever co-ordinate system you like and use the
/convert keyword in AIM_tool and ds9 will convert it to image
co-ordinates.

Also to edit regions you need to go to the edit menu and select region (I
point this out as I forget frequently). You can select circle, ellipse,
polygon or box from the region menu, as these are the shapes my masker
understands. There can be as many regions as you like (though I have never
tried more than 10) in a file.

<img width="364" alt="image_coordinates" src="https://cloud.githubusercontent.com/assets/12392015/16085363/1d97416e-331c-11e6-974a-44c0dfbfc233.png">
