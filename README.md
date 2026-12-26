# Fog Assist

Free, open source web pages that use a phone camera to speak warnings. No app to install and no account. The camera picture is processed on the phone and is not uploaded.

| Page | For | Open |
|---|---|---|
| **Fog Assist** | Motorcycle riders, drivers and walkers: clears haze from the camera picture and calls out vehicles, people, animals and drifting off the road | https://sbatra65-blip.github.io/fog-assist/ |
| **Describe Around Me** | Blind and low-vision people: says what is ahead, such as stairs, people, vehicles, objects on the floor and furniture | https://sbatra65-blip.github.io/fog-assist/describe.html |

Both speak English and Hindi. They are made for Indian roads and homes first.

## Safety: please read

This is an experimental aid, not a safety device.

- **Describe Around Me** must be used with a white cane, a guide dog or a sighted person, never instead of them. It misses things. It does **not** warn about open pits, drains, wires, glass or water, and it can miss stairs. Silence does not mean the way is clear. Do not use it to decide when to cross a road.
- **Fog Assist** cannot see through thick fog. It can only improve what the camera still faintly sees. Look at the road, not the screen. If you cannot see, get well off the road and stop.
- It has been tested mostly on photos and videos, and not yet with blind users.

## How to use it

1. Open a link above in Safari (iPhone) or Chrome (Android). It needs a secure `https` address.
2. Allow the camera, and motion access if asked.
3. The first opening of Describe Around Me downloads about 70 MB of models, so use Wi-Fi.

## How it works

Everything is plain HTML and JavaScript in two files, with no build step.

- `index.html`: haze removal in WebGL2, object detection with TensorFlow.js, and road edge tracking.
- `describe.html`: distance estimation, stairs, vehicle names, home objects and objects on the floor, run with ONNX Runtime Web.
- `stairs.onnx`, `vehicles.onnx`, `home.onnx`, `objects.onnx`: the models. See [STAIRS.md](STAIRS.md), [VEHICLES.md](VEHICLES.md) and [OBJECTS.md](OBJECTS.md) for training data, accuracy and credits.

To run your own copy, fork this repository and turn on GitHub Pages, or serve the folder from any `https` web server.

## Help wanted

- Photos and clips of open pits, drains, broken paving, lifts, escalators and cash counters. Please avoid people's faces and number plates.
- Testing by blind and low-vision users, together with a sighted helper.
- Reports of wrong or missed warnings: open an issue with the exact words it spoke and a photo of the place.

## Licence

The code and the models trained for this project are under the [Apache License 2.0](LICENSE): free to use, change and share, with no warranty.

Third-party parts keep their own licences:

- D-FINE-S detector (`objects.onnx`): Apache-2.0
- Depth Anything V2 Small, metric indoor version, loaded from Hugging Face: Apache-2.0
- TensorFlow.js and COCO-SSD: Apache-2.0
- ONNX Runtime Web: MIT
- Training photos: Google Open Images, FGVD and UVH-26, credited in the model files above
