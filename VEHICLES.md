# Vehicle naming model

`vehicles.onnx` names a vehicle that the detector has already found: auto, car, bus, truck, two-wheeler or other (128x128 picture).

- FGVD, "A Fine-Grained Vehicle Detection (FGVD) Dataset for Unconstrained Roads", IIT Delhi and IIIT Hyderabad, https://zenodo.org/record/7488960, CC BY 4.0.
- UVH-26, AIM @ IISc Bengaluru, https://huggingface.co/datasets/iisc-aim/UVH-26, arXiv:2511.02563, CC BY 4.0. A few hundred photos were used.
- "Other" examples: Google Open Images (images CC BY 2.0).
- Changes made to the data: vehicles were cut out, shrunk, and grouped into the types above.
- Backbone: MobileNetV3-Small (`timm/mobilenetv3_small_100.lamb_in1k`, Apache-2.0), fine-tuned.
- On 8,637 FGVD vehicles kept out of training, at 80 percent certainty: right 99.6 percent of the time when it says auto or car, and 95 percent for bus and truck.
- E-rickshaws are not a separate type and can be called bus or truck. The app says "vehicle" when it is not sure.
