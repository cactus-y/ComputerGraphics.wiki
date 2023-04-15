# Project 1

For the Project 1, I have implemented a basic OpenGL viewer.

NumPy, PyOpenGL, glfw, and PyGLM were used.

************************Requirements************************

*[Orbit](Project%201%201597bcd5d92d4b3d97736242be60c226.md)*: camera orbit around the target point

*[Pan](Project%201%201597bcd5d92d4b3d97736242be60c226.md)*: move both camera and target point along u-axis and v-axis

*[Zoom](Project%201%201597bcd5d92d4b3d97736242be60c226.md)*: move camera forward/backward along w-axis (only for perspective projection)

*[Projection mode change](Project%201%201597bcd5d92d4b3d97736242be60c226.md)*: perspective ↔ orthogonal projection (press ‘v’ key)

*[Draw grid lines](Project%201%201597bcd5d92d4b3d97736242be60c226.md)*

**Introduction**

For this project, many global variables were used because some variables cannot be passed to some functions (like callback functions). These global variables are used in my project:

```bash
### global variables ###

# about camera
g_cam_pos = glm.vec3(0.3, 0.3, 0.3)
g_target = glm.vec3(0.0, 0.0, 0.0)
g_azimuth = 45.0
g_elevation = 45.0
g_dist = glm.distance(g_cam_pos, g_target)
g_persp = True
g_ortho = False

# about vectors
g_up_vector = glm.vec3(0.0, 1.0, 0.0)
g_w_vec = glm.normalize(g_cam_pos - g_target)
g_u_vec = glm.normalize(glm.cross(glm.vec3(0.0, 1.0, 0.0), g_w_vec))
g_v_vec = glm.cross(g_w_vec, g_u_vec)

# about mouse
g_mouse_right = False
g_mouse_left = False
g_last_x = 0.
g_last_y = 0.
g_zoom = 1.0

########################
```

`g_cam_pos` saves the coordinate of the camera. Its initial value is (0.3, 0.3, 0.3)

`g_target` is the point that the camera is looking at, and its initial value is (0.0, 0.0, 0.0). 

`g_azimuth` and `g_elevation` are the azimuth and elevation angles of the camera, respectively. `g_dist` is the distance between the camera and the target, which is calculated based on `g_cam_pos` and `g_target`. 

`g_persp` and `g_ortho` are boolean variables that indicate the current projection mode.

`g_up_vector` indicates the up vector, which direction is “up”. This is used for calculating the View matrix.

`g_w_vec`, `g_u_vec`, `g_v_vec` are u, v, w vectors of the camera. They are used when the camera is panned.

`g_mouse_right` and `g_mouse_left` are boolean values which indicate the mouse right or left button is continuously pressed.

`g_last_x` and `g_last_y` return the last position of the cursor when the mouse’s button was pressed.

`g_zoom` saves the scale factor. This will be multiplied by the `g_dist`. That value will be the radius of the sphere, camera’s orbit around the target point. 

**********[Orbit](Project%201%201597bcd5d92d4b3d97736242be60c226.md)**********

- When the mouse left button is pressed, change `g_mouse_left` to True, and save the current cursor position into `g_last_x` and `g_last_y` in `mouse_button_callback` function.
- `cursor_callback` function calculates the azimuth angle and elevation angle if the mouse button is kept pressed. It calculates x changes(`delta_x`) and y changes(`delta_y`) and applies sensitivity (0.5 in this code). These values are added to `g_azimuth` and `g_elevation`. Finally, `g_last_x` and `g_last_y` are updated to the current x position and y position of the cursor.
- Inside the `main` function, there is an infinite while loop. In this loop, firstly, it checks the up vector. If `cos(g_elevation)` is lower than 0, up vector is flipped, so `g_up_vector` is updated into (0, -1, 0). Otherwise, `g_up_vector` is (0, 1, 0).
- After that, u, v, w vectors are updated. They will be used for panning the camera.
- Now, camera’s position coordinates are updated by following this code:

```bash
g_cam_pos.x = g_target.x + g_zoom * g_dist * np.cos(np.radians(g_azimuth)) * np.cos(np.radians(g_elevation))
g_cam_pos.y = g_target.y + g_zoom * g_dist * np.sin(np.radians(g_elevation))
g_cam_pos.z = g_target.z + g_zoom * g_dist * np.cos(np.radians(g_elevation)) * np.sin(np.radians(g_azimuth))
```

- Finally, view matrix V is calculated by `glm.lookAt(g_cam_pos, g_target, g_v_vec)`

******[Pan](Project%201%201597bcd5d92d4b3d97736242be60c226.md)******

- Similarly, when the mouse right button is pressed, change `g_mouse_right` to True, and save the current cursor position into `g_last_x` and `g_last_y` in `mouse_button_callback` function.
- `cursor_callback` function calculates `delta_x` and `delta_y` and they are multiplied by 0.05. After that, these are multiplied by `g_u_vec` and `g_v_vec` respectively (move along u-vector and v-vector). These results are added into both `g_cam_pos` and `g_target`. Finally, `g_last_x` and `g_last_y` are updated to the current x and y positions of the cursor.
- Inside the `main` function, V matrix is updated according to the changed camera position and target point.

********[Zoom](Project%201%201597bcd5d92d4b3d97736242be60c226.md)********

- `scroll_callback` function receives the `xoffset` and `yoffset` when the mouse wheel is scrolled. If `g_zoom - (offset * 0.1)` is less than 0.001, `g_zoom` is fixed to 0.001, which means this is the maximum zoom-in scale. Otherwise, `g_zoom = g_zoom - offset*0.1`(decreasing `g_zoom` means zoom-in).
- Because the radius of the camera orbit is `g_zoom * g_dist`, camera will move forward along w-axis when it is zoomed-in.
- This zoom-in/zoom-out works properly only for the perspective projection. Because orthogonal projection does not have “perspective,” zoom does not work properly.
    
    ** In Blender, when the camera zoomed-in at maximum scale, camera cannot be panned, so I checked the `g_zoom` value in the panning code.
    

************************************[Projection Mode](Project%201%201597bcd5d92d4b3d97736242be60c226.md)************************************

- When the key ‘v’ is pressed, `key_callback` catches the keyboard input and change the `g_persp` and `g_ortho` values.

******************[Drawing grid lines and cube](Project%201%201597bcd5d92d4b3d97736242be60c226.md)******************

- To see the changes, I drew white grid lines, red x-axis, green z-axis, and a cube.
- Each grid was 0.1, and those lines were in range of -3 ≤ x ≤ 3 and -3 ≤ z ≤ 3.
- Cube’s sides have 6 different colors, and the length of the edge was 0.2.