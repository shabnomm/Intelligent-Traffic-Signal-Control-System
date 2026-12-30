# Intelligent Traffic Signal Control System

A computer vision prototype that counts vehicles on four approaches to an intersection, shares out green time by density, and gives priority to an ambulance.

## How it works

1. **Detect:** YOLOv8s counts cars, motorcycles, buses and trucks in four video feeds, one per lane. A separate demo tracks vehicles with ByteTrack.
2. **Time:** a 120-second cycle is split between the lanes. Each lane gets at least 10 seconds, and the rest is shared in proportion to vehicle count.
3. **Prioritise:** a pretrained Roboflow model checks a video for an emergency vehicle. If it finds one, the chosen lane gets 60 seconds of green and the others stay red.

## Result on the sample videos

| Lane | Average vehicles | Green time |
| :-- | --: | --: |
| North | 17.9 | 42 s |
| South | 9.3 | 27 s |
| East | 12.2 | 32 s |
| West | 5.8 | 19 s |

Compared with a fixed 30-second green per lane, the estimated wait per vehicle falls from 90.0 to 86.6 seconds (3.8%). This is a calculation from red time, not a traffic simulation or a field test.

## Run it

Open `Intelligent_Traffic_Signal_Control_System.ipynb` in Google Colab, choose a T4 GPU, and set your own [Roboflow](https://roboflow.com) API key in the emergency detection section. The notebook downloads its sample videos from Pexels.

## Limits

- The four feeds are unrelated stock videos, not one real intersection.
- The lane of the emergency vehicle is set by hand in the notebook.
- Detection accuracy was not measured against labelled data.

## Documentation

- [Software requirements specification](https://gist.github.com/shabnomm/bdd443b17d7ca2249df6d1f20a3d6b37)
- [Technical design document](https://gist.github.com/shabnomm/c1726ad303c2f6cd644cd49b82c62888)
