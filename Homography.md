## Overview
Another solution for translating video point into 2D representation.

Same points used as in [Neural network points example](https://github.com/Th3NiKo/Football-players-detection/wiki/Neural-network)

## Gradient representation
Same as in [Neural network points example](https://github.com/Th3NiKo/Football-players-detection/wiki/Neural-network) it is possible to show how whole homography matrix works on whole field.

**Video gradient representation**

![Sample frame](https://raw.githubusercontent.com/Th3NiKo/Football-players-detection/master/images/gradient.png)

**2D field representation**

![Sample frame](https://raw.githubusercontent.com/Th3NiKo/Football-players-detection/master/images/homographyOut.png)

## Code

```python
h, status = cv2.findHomography(np.array([pts_video]), np.array([pts_image]))
```
Create homography matrix _h_ using predefined points arrays.

***

```python
def transformPoint(pts)
```

Transform point from video to 2D representation using homography matrix.

``` pts ``` - [ x , y ] array representing single point from video

``` output ``` - [ x , y ] array representing single point in 2D representation