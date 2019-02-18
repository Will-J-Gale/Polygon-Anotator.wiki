## Saving
To save the segmentation click File -> Save (or Ctrl+S)

This saves an image of your polygons and also a pickle file containing all the polygon point positions and colors of each polygon, for example:

## Workflow image
![alt text](https://github.com/Will-J-Gale/Polygon-Anotator/blob/master/Wiki%20Images/Workflow.png)


## Saved Mask
![alt text](https://github.com/Will-J-Gale/Polygon-Anotator/blob/master/Wiki%20Images/Output_Example.png)

## Saved Pickle Output 
_(not actual output values, just an example)_
```python
polygon = [
    {
        'color': [255, 0, 0], 
        'controls': [[p1Y, p1Y], [p2Y, p2Y], [p3Y, p3Y], [p4Y, p4Y]]    
    },
    {
        'color': [0, 255, 0], 
        'controls': [[p1Y, p1Y], [p2Y, p2Y], [p3Y, p3Y], [p4Y, p4Y], [p5Y, p5Y]]    
    },
    {
        'color': [0, 255, 255], 
        'controls': [[p1Y, p1Y], [p2Y, p2Y], [p3Y, p3Y], [p4Y, p4Y], [p5Y, p5Y]]    
    }
]
```