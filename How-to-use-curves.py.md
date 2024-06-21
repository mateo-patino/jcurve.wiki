### `curves.py`
The `curves.py` file has **six variables** you can modify to control different characteristics of the plot produced.

1. `VIEW` (True/False bool): indicate whether to manually *adjust the view of the plot**. If set to `False`, the code will automatically set a default view of the plot.
  
2. `VIEW_BOUNDS` (Python list): If `VIEW` is set to `True`, you can **provide the bounds of the view frame** by writing `VIEW_BOUNDS = [x1, x2, y1, y2]`. `x1` and `y1` are the lower x and y limits of the plot, while `x2` and `y2` are the upper limits.
  
3. `ADD_DIVERGENCE_MOTION` (True/False bool): If set to `True`, the **parabolic free fall motion** after the object's trajectory diverges from the curve **will be displayed in the plot**. The point at which the object stops being in contact with the curve will be marked by a dark **X**. The object's position, speed, and acceleration at the divergence point will be printed to the terminal. If set to `False`, the free fall trajectory will not be displayed.

4. `ADD_TEXTBOX` (True/False bool): indicate whether to **add a text box to the bottom-right corner of the plot** displaying the initial physical conditions. If set to `False`, no text box will be displayed.

5. `ADD_BEST_FIT` (True/False bool): Indicate whether to **calculate and display best-fit polynomial models** alongside the constant-jerk curve. If set to `False`, no best-fit curves will be displayed.
6. `BEST_FIT_MODELS` (Python dictionary): if `ADD_BEST_FIT` is set to `True`, you can indicate **what polynomial models** you'd like to plot along with **their corresponding initial guesses** (a rough initial guess for the coefficients of the polynomial's terms must be provided). You can do this by writing `BEST_FIT_MODELS = {"N_poly": [a, b, c, ...]}`.
    * `N` is the degree of the desired polynomial, and `[a, b, c, ...]` is a **list containing the coefficients for the initial guess** of             that `N`-degree polynomial. Note that for an `N`-degree polynomial, the list must contain `N` coefficients and one y-intercept             constant for a total of `N+1` values.
    * You can plot one or more polynomial models at a time by **separating each polynomial-coefficient pair in the dictionary with a comma**.         For example, to plot three `N`, `M`, and `K`-degree polynomials, you can change
   `BEST_FIT_MODELS` to
```
    BEST_FIT_MODELS = {"N_poly": [a1, b1, c1, ...], "M_poly": [a2, b2, c2, ...], "K_poly": [a3, b3, c3, ...]}
```
#### Example 1 

<img width="1198" alt="curves py example 1" src="https://github.com/MateoGitIt/constant-jerk-curve/assets/96802084/47666a24-997d-4891-a071-a3ad6ecc256b">

*Variable configuration*:
```
VIEW = True
VIEW_BOUNDS = [-600, 1000, -1100, 500]
ADD_DIVERGENCE_MOTION = True
ADD_TEXTBOX = True
ADD_BEST_FIT = True
BEST_FIT_MODELS = {"5_poly": [1, 1, 1, 1, 1, 1], "8_poly": [1, 1, 1, 1, 1, 1, 1, 1, 1]}
```
*Initial physical conditions*: 
```
TANGENTIAL_JERK = 0.5
GRAVITATIONAL_ACCELERATION = 9.81
INITIAL_ACCELERATION = 0.1
INITIAL_SPEED = 1
INITIAL_HEIGHT = 300
CURVE_HORIZONTAL_LENGTH = 800
TIME_DURATION = 19
STEP_SIZE = 0.01
TIME_INCREMENT = 0.01
DECIMALS_TO_ROUND = 5
Q_FACTOR = 1
```
#### Example 2

<img width="1234" alt="curves py example 2" src="https://github.com/MateoGitIt/constant-jerk-curve/assets/96802084/ac7bb92a-4d3d-4087-8b70-5e268ea75ead">

*Variable configuration*:
```
VIEW = True
VIEW_BOUNDS = [-300, 1000, -200, 200]
ADD_DIVERGENCE_MOTION = True
ADD_TEXTBOX = True
ADD_BEST_FIT = True
BEST_FIT_MODELS = {"3_poly": [1, 1, 1, 1], "5_poly": [1, 2, 3, 4, 5, 6], "10_poly": [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]}
```

*Initial physical conditions*: 
```
TANGENTIAL_JERK = -0.5
GRAVITATIONAL_ACCELERATION = 9.81
INITIAL_ACCELERATION = 7
INITIAL_SPEED = 10
INITIAL_HEIGHT = 100
CURVE_HORIZONTAL_LENGTH = 800
TIME_DURATION = 18
STEP_SIZE = 0.01
TIME_INCREMENT = 0.01
DECIMALS_TO_ROUND = 5
Q_FACTOR = 1
```

Example 3



 
