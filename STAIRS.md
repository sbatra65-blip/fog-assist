# Stairs model

`stairs.onnx` marks which cells of a 7x7 grid contain stairs in a 224x224 picture.

- Training photos and boxes: Google Open Images V5/V6, class "Stairs" (images CC BY 2.0, annotations CC BY 4.0), about 8,800 photos.
- Backbone: MobileNetV3-Large (`timm/mobilenetv3_large_100.ra_in1k`, Apache-2.0), fine-tuned.
- Held-out test (469 photos): 86% of large stairs found at threshold 0.5; 15% false alarms on look-alikes such as ladders, railings and shelves.
- It misses stairs, above all ones seen flat from a landing. It is not trained on single steps, kerbs, drains or potholes.
- An aid only, to be used with a white cane or guide dog.
