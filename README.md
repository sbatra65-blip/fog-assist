# Fog Assist

A free, open source web page that uses a phone camera to clear haze from the picture and speak warnings, for motorcycle riders, drivers and walkers. There is no app to install and no account. The camera picture is processed on the phone and is not uploaded.

**Open it:** https://sbatra65-blip.github.io/fog-assist/

It speaks English and Hindi, and is made for Indian roads first.

## Safety: please read

This is an experimental aid, not a safety device.

- It cannot see through thick fog. It can only improve what the camera still faintly sees.
- It misses things, and distances are rough. Silence does not mean the road is clear.
- Look at the road, not the screen. If you cannot see, get well off the road and stop.
- It has been tested mostly on photos and videos.

## What it does

- Clears haze from the live camera picture
- Calls out vehicles, people and animals ahead, and warns when you are closing in fast
- Warns when you drift off the road, using painted lines, or the change from road to plants and soil where there is no paint
- Has motorcycle, car and walking modes, and tries to ignore your own handlebar or dashboard

## How to use it

1. Open the link in Safari (iPhone) or Chrome (Android). It needs a secure `https` address.
2. Fix the phone firmly in a mount, with the camera facing the road.
3. Allow the camera, choose your mode, and listen.

## How it works

Plain HTML and JavaScript in one file, `index.html`, with no build step: haze removal in WebGL2, object detection with TensorFlow.js, and road edge tracking.

To run your own copy, fork this repository and turn on GitHub Pages, or serve the folder from any `https` web server.

`describe.html`, the `.onnx` files and their notes belong to a separate project. They are kept here only so that old links keep working.

## Help wanted

Reports of wrong or missed warnings: open an issue with the exact words it spoke and a photo of the place. Please avoid people's faces and number plates.

## Licence

[Apache License 2.0](LICENSE): free to use, change and share, with no warranty. TensorFlow.js and COCO-SSD are Apache-2.0.
