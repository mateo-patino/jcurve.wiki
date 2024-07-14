The hodograph.py file has five variables you can modify to produce a hodograph of the jerk and acceleration vectors of the object traveling along the curve. 

1. `VECTORS` (list of tuples): indicate **what vectors  and components you would like to display**. The syntax for using this variable is `VECTORS = [(“vector”, scale, “components”)]`. 
- `"vector"`, the first element of the tuple, should be a string indicating what total vector should be plotted. Write `"jerk"` to display the total jerk vector and `"accel"` to display the total acceleration vector. 
- The second element in the tuple, `scale`, indicates a scalar factor by which to increase the apparent size of `"vector"`. The magnitudes of acceleration and jerk are small relative to the size of the curve, so they must be scaled up to be properly seen in the animation. 
- `"components"` is the third element of the tuple and is a string indicating what vector components to display alongside the total vector. Write `"xy"` to display the vector components of `"vector"` along the xy axis or `"tang_norm"` to display the tangential and normal components. If you only want to see the total acceleration and jerk vectors, write an empty string `""` instead. 
- You can display more than one vector and its component at a time by adding a second tuple to the list: `VECTORS = [("vector1", scale1, "components1"), ("vector2", scale2, "components2")]`.

2. `FRAMES` (integer): indicate the **number of frames in the animation**. A high number of frames makes the animation slower and smoother. This variable works by creating a set of evenly spaced points along the curve, where each point corresponds to a frame in the animation to display the vectors at.

3. `PAUSE` (float): indicate the **time pause between each frame of the animation** in seconds. Small values make the animation smoother and may make it faster or slower depending on the number of `FRAMES`. 

4. `VIEW_BOUNDS` (Python list): If `VIEW` is set to True, **you can provide the bounds of the view frame** by writing `VIEW_BOUNDS = [x1, x2, y1, y2]`. `x1` and `y1` are the lower x and y limits of the plot, while `x2` and `y2` are the upper limits.

5. `ADD_DIVERGENCE_MOTION` (True/False bool): If set to `True`, the **parabolic free fall motion after the object's trajectory diverges from the curve will be displayed in the plot**. The point at which the object stops being in contact with the curve will be marked by a dark X. The object's position, speed, and acceleration at the divergence point will be printed to the terminal. If set to `False`, the free fall trajectory will not be displayed.