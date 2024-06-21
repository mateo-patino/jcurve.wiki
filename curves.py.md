### `curves.py`
The `curves.py` file has six variables you can modify to control different characteristics of the plot produced.

- `VIEW` (True/False bool): indicate whether to manually adjust the view of the plot. If set to `False`, the code will automatically set a default view of plot.
  
- `VIEW_BOUNDS` (Python list): If `VIEW` is set to `True`, then you can provide the bounds of the view frame by writing `VIEW_BOUNDS = [x1, x2, y1, y2]`. `x1` and `y1` are the lower x and y limits of the plot, while `x2` and `y2` are the upper limits.
  
- `ADD_DIVERGENCE_MOTION` (True/False bool): If set to `True`, the parabolic free fall motion after the object's trajectory diverges from the curve will be displayed in the plot. The point at which the object stops being in contact with the curve will be marked by a dark **X**. The object's location, speed, and acceleration at the divergence point will be printed to the terminal. If set to `False`, the free fall trajectory will not be displayed.

- `ADD_TEXTBOX` (True/False bool): 

- 
- `ADD_BEST_FIT` (True/False bool):
- `BEST_FIT_MODELS` (Python dictionary): 

<img width="1440" alt="curves py example 1" src="https://github.com/MateoGitIt/constant-jerk-curve/assets/96802084/43ac9d3e-a836-4bd1-b500-159c833c233a">

  
