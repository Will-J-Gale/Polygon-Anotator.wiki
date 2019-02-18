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