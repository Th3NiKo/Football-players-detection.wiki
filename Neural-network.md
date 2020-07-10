## Overview

Final step of whole program is to translate found players position into 2D field. Its quite hard problem, because all cameras are different and can be placed in varied places. This aproach uses neural network to find out translation.

**Structure:**
* 2 inputs (Video position)
* 1024 hidden units layer
* 512 hidden units layer
* 2 outputs (2D field position)

The idea is to manually find (easy to target) points and their translations. Later use them to find out translation model. Below are example points which you can use.

![Neural network points example](https://github.com/Th3NiKo/Football-players-detection/blob/master/images/neuralPoints.png?raw=true)

## Gradient representation
It is possible to show how translation looks, using one gradient which will represent video frame. Below gradient image are presented translations to 2D field, using same colors as in gradient image

**Video gradient representation**

![Sample frame](https://raw.githubusercontent.com/Th3NiKo/Football-players-detection/master/images/gradient.png)

**2D field representation on 1024 x 512 neural net**

![Sample frame](https://raw.githubusercontent.com/Th3NiKo/Football-players-detection/master/images/1024x512.png)

## Learn model (learnPoints.py)

``` pts_video and pts_image ``` - manually choosen points from video and their representation in 2D field

``` testX and testY ``` - optionally, if you want to test your model you can specify some test points. I prefer to test it later manually and show whole representation image.

``` criterion = nn.MSELoss() ``` - Loss function (Mean Squared Error)

``` optimizer = optim.Adam(model.parameters()) ``` - Optimization alghoritm adam

Model is saved to ``` points.pth ``` and weights ~ 2MB so it is quite compact.

## Use model (neural.py)
```python
def transformPoint(point):
```

Transform point from video to 2D Field.