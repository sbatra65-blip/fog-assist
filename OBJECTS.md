# Object models for homes and shops

`objects.onnx` finds common objects such as sofa, table, chair, bed, TV and fridge.

- D-FINE-S trained on COCO, by Peng et al., https://github.com/Peterande/D-FINE, Apache-2.0. Quantized ONNX conversion from https://huggingface.co/onnx-community/dfine_s_coco-ONNX, file unchanged.
- The version trained on Objects365 is not used, because its terms for commercial use are unclear.

`home.onnx` marks things in an 8x8 grid: door, switchboard, cupboard, drawers, shelf, mirror, washing machine, stove, tap, window, curtain and fan.

- Trained on about 7,400 photos from Google Open Images V6 (images CC BY 2.0, annotations CC BY 4.0), and on drawn Indian-style switchboards.
- Backbone: MobileNetV3-Large (`timm/mobilenetv3_large_100.ra_in1k`, Apache-2.0), fine-tuned.
- On 669 photos kept out of training, at 60 percent certainty: switchboards found 82 percent, drawers 70 percent, shelves 83 percent, doors 43 percent.
- It does not know lifts, escalators or cash counters. Glass doors are likely to be missed.
