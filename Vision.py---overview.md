# Vision.py

***

## Statics
```python 
backSub = cv2.createBackgroundSubtractorKNN(detectShadows=False) 
```

Create background substractor which allow to delete all not moving static pixels.

![Background sub example](https://github.com/Th3NiKo/Football-players-detection/blob/master/images/backgroundsub.png?raw=true)

***

```python 
lower_team1 = np.array([0,0, 0])
upper_team1 = np.array([34, 256, 256])

lower_team2 = np.array([35,2, 130])
upper_team2 = np.array([110, 140, 255]) 
```

These are HSV color ranges (for each team) to adjust. I recommend to manually cut players and use histogram to find out H S V ranges.

## Functions

```python
def crop_frame(frame): 
```

Crop frame (we want only field, not stands and fans) by points array ``` [[126,634], [935,690],[1770,655], [1280,460],[581,450]] ```. These values are hard-coded for sample video. In order to use your own, you need to find out shape of field. 

***

```python 
def create_blob_detector(roi_size=(22, 22), ...): 
```

It is contour detector with special adjustments and resctrictions. 

![Player keypoints example](https://github.com/Th3NiKo/Football-players-detection/blob/master/images/PlayersKeypoints.png?raw=true)


***

```python 
def get_mouse(event,x,y,flags,param):
```

Function which allow to print click position on console.

***

```python
def apply_morph(img, morph_type=cv2.MORPH_CLOSE, kernel_size=(3,3), make_gaussian=False):
```

Shortcut for using morphological operations.

***

```python
def get_contours(img):
```

Return contours from image.

***

```python
def draw_contours(img,contours):
```

Draw contours on image.

***

```python
def extract_players(frame,img,min_area, max_area, counter):
```

Experimental function to retrive and save to files all players (based on their height and width on video)

``` frame ``` - Frame used for finding contours

``` img ``` - Frame used for image output

``` min_area, max_area```  - min and max area which represent player 

``` counter ``` - frame counter used for naming files 


***
