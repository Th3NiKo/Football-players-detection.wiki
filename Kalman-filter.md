Kalman filter is used to predict player position in next frame. 

If you want to understand alghoritm I recommend these links:

Polish: [https://forbot.pl/blog/filtr-kalmana-w-praktyce-3-przyklady-z-kodami-id7342](https://forbot.pl/blog/filtr-kalmana-w-praktyce-3-przyklady-z-kodami-id7342)

English: [https://www.bzarg.com/p/how-a-kalman-filter-works-in-pictures/](https://www.bzarg.com/p/how-a-kalman-filter-works-in-pictures/)

***

```python
def updatePosition(self,position):
```

Update new position of player into alghoritm.

***

```python
def predictPosition(self):
```

Predict next position.
