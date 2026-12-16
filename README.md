# Object Detection with Transformers: DETR vs RT-DETR

Inference with pretrained (COCO) transformer detectors, with each output explained step by step.

## What's inside
- DETR pipeline, with predictions decoded by hand (no NMS)
- Hungarian matching demo
- RT-DETR on the same image
- Side-by-side comparison
- Reusable `detect_and_show()` function for any image

## Models
- `facebook/detr-resnet-50`
- `facebook/detr-resnet-101`
- `PekingU/rtdetr_r50vd`

## Run
    pip install transformers timm torch scipy matplotlib pandas pillow

Open `transformer_object_detection.ipynb`, set `IMAGE_PATH`, and run all cells.

## Notes
Models are used for inference only, with no training. Timings depend on hardware and warm-up.

## Credits
Sample image: Pexels (photo by Vladimir Srajber).
