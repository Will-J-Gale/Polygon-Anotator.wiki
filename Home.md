# Polygon Annotator
Polygon Annotator is very simply to use, you simply load in your image(s) and draw different colored polygons around the items you want to classify

## Loading a single image
To load a single image simply click File -> Open File (or Ctrl+O) and choose the file you want to load.

## Loading a folder of images
To load a folder of images simply click File -> Open Folder (or Ctrl+Shift+O) and choose the folder containing all of your images.

## Adding polygons
To add a polygon to the image, first choose a color using the "Polygon Color" drop-down menu, or click the "Custom "Color button, both are located in the left menu.

Once you have selected a color, click the "Draw Polygon" button which will add cross hairs to your mouse and will enable you to start drawing a polygon on your image.

Simply click in the positions you want your polygon to occupy and when you are happy with the polygon press the ESC key to stop drawing.

## Manipulating drawn polygons
There are two way to manipulate polygons, either move it as a whole, or move individual points

To move the polygon as a whole, click and hold anywhere inside the polygon and move the mouse to move the polygon. You will not be able to move the polygon outside of the image.

To move an individual point, click on the point you wish to move and drag it around

## Adding points to existing polygons
When you have selected a polygon (by clicking on it) you can add points at any of the lines in the selected polygon. If you hover your mouse over one of the lines, a new circle will appear, when this happens simply click the line to add a point at that position.

## Deleting points from polygon
To delete a point from a polygon, hover over the point you want to delete, right click and click "Delete Control"

## Deleting polygon
To delete a polygon, when you have selected a polygon, either right click on it and click "Delete Polygon" or press the DEL key

## Changing Colors 
To change the color of a polygon, first select it, then either press the "Change Color" button on the left menu or right click and click "Change Color"

## Saving
To save the segmentation click File -> Save (or Ctrl+S)

This saves an image of your polygons and also a pickle file containing all the polygon point positions and colors of each polygon, for example:

```python
polygon = [
    {
        'color': [r, g, b], 
        'controls': [[p1Y, p1Y], [p2Y, p2Y], [p3Y, p3Y], [p4Y, p4Y]]    
    },
    {
        'color': [r, g, b], 
        'controls': [[p1Y, p1Y], [p2Y, p2Y], [p3Y, p3Y], [p4Y, p4Y], [p5Y, p5Y]]    
    },
]
```

ADD EXAMPLE