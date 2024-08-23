The hodograph.py file has five variables you can modify to produce a hodograph of the jerk and acceleration vectors of the object traveling along the RK4 curve. 

1. `VECTORS` (Python list of tuples): indicate **what vectors and components you would like to display**. The syntax for using this variable is `VECTORS = [(“vector”, scale, “components”)]`. 
- `"vector"`, the first element of the tuple, should be a string indicating what total vector should be plotted. Write `"jerk"` to display the total jerk vector and `"accel"` to display the total acceleration vector. 
- The second element in the tuple, `scale`, indicates a scalar factor by which to increase the apparent size of `"vector"`. The magnitudes of acceleration and jerk are small relative to the size of the curve, so they must be scaled up to be properly seen in the animation. 
- `"components"` is the third element of the tuple and is a string indicating what vector components to display alongside the total vector. Write `"xy"` to display the vector components of `"vector"` along the x and y axes of the grid or `"tang_norm"` to display the tangential and normal components. If you only want to see the total acceleration and jerk vectors, write an empty string `""` instead. 
- You can display more than one vector and its component at a time by adding a second tuple to the list: `VECTORS = [("vector1", scale1, "components1"), ("vector2", scale2, "components2")]`.
- You must indicate at least a `"vector"` and `scale` per tuple. For example, this definition of `VECTORS` would yield an error: `VECTORS = [("accel"), ("jerk")]`. If you wish to see the real-sized vectors, the right definition to use would be `VECTORS = [("accel", 1), ("jerk", 1)]`.

2. `FRAMES` (integer): indicate the **number of frames in the animation**. A high number of frames makes the animation slower and smoother. This variable works by creating a set of evenly spaced points along the curve, where each point corresponds to a frame in the animation to display the vectors at.

3. `PAUSE` (float): indicate the **time pause between each frame of the animation** in seconds. Small values make the animation smoother and may make it faster or slower depending on the number of `FRAMES`. 

4. `VIEW_BOUNDS` (Python list): **You can provide the bounds of the view frame** by writing `VIEW_BOUNDS = [x1, x2, y1, y2]`. `x1` and `y1` are the lower x and y limits of the plot, while `x2` and `y2` are the upper limits. **Note:** If your view bounds don't create a square grid, the relative angles between the vectors, their components, and the curve may look wrong because `matplotlib` automatically readjusts the vector arrows to fit into a non-square coordinate system (i.e. **Example 6**).

5. `ADD_DIVERGENCE_MOTION` (True/False bool): If set to `True`, the **parabolic free fall motion after the object's trajectory diverges from the curve will be displayed in the plot**. The point at which the object stops being in contact with the curve will be marked by a dark X. The object's position, speed, and acceleration at the divergence point will be printed to the terminal. If set to `False`, the free fall trajectory will not be displayed.

6. The **hodograph animation can be paused** by pressing P, ESCAPE, or ENTER on your keyboard. Make sure to click on the `matplotlib` window containing the animation first, and then press either key so it is detected by the application. You will see information printed to the terminal about the vectors and components in the hodograph at the specific frame the animation was paused.

#### Example 1 

<img width="616" alt="hodoex1" src="https://github.com/user-attachments/assets/b09b76d7-4e76-4593-9874-6370f4f96bff">

*Terminal*:

<img width="228" alt="Screenshot 2024-08-01 at 9 32 11 PM" src="https://github.com/user-attachments/assets/a894442e-777a-4e30-96f0-45dd283405b8">

*Variable configuration*:
```
VECTORS = [("accel", 10), ("jerk", 10)]
FRAMES = 750
PAUSE = 0.01
VIEW_BOUNDS = [0, 275, -200, 175]
ADD_DIVERGENCE_MOTION = False
```

#### Example 2 

<img width="610" alt="Screenshot 2024-08-01 at 9 47 54 PM" src="https://github.com/user-attachments/assets/0b8a0ea2-e92e-4338-9a27-e4b7e392d4c9">


*Terminal*:

<img width="231" alt="Screenshot 2024-08-01 at 9 48 13 PM" src="https://github.com/user-attachments/assets/db0ea5c9-58d4-4c32-8a11-69c96aec836c">


*Variable configuration*:
```
VECTORS = [("accel", 15), ("jerk", 30)]
FRAMES = 1000
PAUSE = 0.01
VIEW_BOUNDS = [0, 275, -200, 175]
ADD_DIVERGENCE_MOTION = False
```

#### Example 3

<img width="599" alt="Screenshot 2024-08-01 at 9 56 35 PM" src="https://github.com/user-attachments/assets/9b48b29a-7991-4e15-a014-803df0ca6070">

*Terminal*:

<img width="236" alt="Screenshot 2024-08-01 at 9 59 35 PM" src="https://github.com/user-attachments/assets/a4c1ba72-dc77-471d-8efd-de2b829b6f92">

*Variable configuration*:
```
VECTORS = [("accel", 10, "xy"), ("jerk", 20, "xy")]
FRAMES = 1000
PAUSE = 0.001
VIEW_BOUNDS = [0, 120, -50, 50]
ADD_DIVERGENCE_MOTION = False
```
By adding `"xy"` to each vector's tuple, the application displays the components of jerk and acceleration along the x and y axes.

#### Example 4

<img width="594" alt="Screenshot 2024-08-01 at 10 09 58 PM" src="https://github.com/user-attachments/assets/0e2cbe06-b04a-466f-8508-c14afc02ec38">

*Terminal*:

<img width="235" alt="Screenshot 2024-08-01 at 10 10 32 PM" src="https://github.com/user-attachments/assets/cd656fdc-111d-41bd-b4eb-e42c88a1c123">

*Variable configuration*:
```
VECTORS = [("jerk", 20, "tang_norm")]
FRAMES = 1000
PAUSE = 0.001
VIEW_BOUNDS = [0, 120, -50, 50]
DIVERGENCE_MOTION = False
```
By adding `"tan_norm"` to the jerk tuple, the components of jerk that are tangential and normal to the curve are displayed. Note that you don´t need to use two tuples every time you run `hodograph.py`; this example only shows jerk because only one tuple for this element was passed into `VECTORS`.

#### Example 5

<img width="603" alt="Screenshot 2024-08-01 at 10 40 16 PM" src="https://github.com/user-attachments/assets/06c02fad-78dc-4ed8-a9ed-fa43b25a33b2">

*Terminal*:

<img width="238" alt="Screenshot 2024-08-01 at 10 42 17 PM" src="https://github.com/user-attachments/assets/794ce497-528e-4529-92ac-d80419089507">

*Variable configuration*:
```
VECTORS = [("jerk", 20, "tang_norm"), ("accel", 15, "tang_norm")]
FRAMES = 1000
PAUSE = 0.001
VIEW_BOUNDS = [0, 400, -200, 200]
DIVERGENCE_MOTION = True
```
#### Example 6

<img width="599" alt="Screenshot 2024-08-01 at 10 48 41 PM" src="https://github.com/user-attachments/assets/3080bdc4-bea3-49ff-8c0b-37524c77497e">

*Terminal*:

<img width="231" alt="Screenshot 2024-08-01 at 10 48 56 PM" src="https://github.com/user-attachments/assets/6ed9567d-d551-48de-9fc3-374558727358">

*Variable configuration*:
```
VECTORS = [("accel", 10, "tang_norm")]
FRAMES = 1000
PAUSE = 0.001
VIEW_BOUNDS = [0, 300, -200, 200]
DIVERGENCE_MOTION = True
```
Note that the normal component of acceleration does not look perpendicular to the curve because `VIEW_BOUNDS = [0, 300, -200, 200]` does not create a square coordinate grid. **Only in square coordinate grids** will the vectors and their relative angles with the curve remain visually truthful. 
