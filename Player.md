## Class describing single player.

***

```python
def updatePosition(self,newx, newy):
```

Update new position of player.

***

```python
def getPoint2F(self):
```

Get player position as tuple (x,y).


***

```python
def updateToNearest(self,keypoints,actual_frame):
```

Try to update player position to nearest keypoint (in some range). If there are no keypoints in range try to predict movement with kalman filter.

``` keypoints ``` - blob detector keypoints

***

```python
def drawPlayerAsCircle(self,img):
```

Draw single player as circle and text.

***

```python
def drawPlayerOnPitch(self,img):
```

Draw single player on 2D field.

***

```python
def drawPlayerHistory(self,video_img, pitch_img):
```

Draw player history movement on both video and pitch.

***

```python
def tryFindPos(self,distances):
```

Try to find next player position based on movement vector (calculated from history). Function is only used when kalman filter isn't ready yet. I dont recommend using it.


## Global managment functions

***

```python
def updateAllPlayers(playersList,keypointsTeam1,keypointsTeam2,actual_frame):
```

Update all players position to closest keypoints.

``` playerList ``` - list of players objects

``` keypointsTeam1, keypointsTeam2 ``` - blob detector keypoints for both teams

***

```python
def drawAllPlayers(playerList,video_img, pitch_img):
```

Draw all players on both video and pitch.