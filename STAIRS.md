# Stairs model

`stairs.onnx` marks which cells of a 7x7 grid contain stairs in a 224x224 picture.

- Training photos and boxes: Google Open Images V5/V6, class "Stairs" (images CC BY 2.0, annotations CC BY 4.0), about 8,800 photos.
- Fine-tuned further on frames from the app owner's own videos of two staircases and a street; those frames are not published. Then fine-tuned again with cartons drawn on floors (not stairs) and on stairs (still stairs), plus Open Images photos of boxes, bins and suitcases, so that a box is not taken for a step.
- Backbone: MobileNetV3-Large (`timm/mobilenetv3_large_100.ra_in1k`, Apache-2.0), fine-tuned.
- Held-out test (469 photos): 98 of 107 large stairs found, with 58 false alarms on 302 look-alikes such as ladders, railings and shelves (whole picture at 0.5, or enlarged floor area at 0.65).
- It misses stairs, above all ones seen flat from a landing. It is not trained on single steps, kerbs, drains or potholes.
- An aid only, to be used with a white cane or guide dog.
