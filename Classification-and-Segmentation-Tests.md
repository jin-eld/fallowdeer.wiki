Testing an image that shows multiple deer with various models.

## Whole Deer

As far as I can tell the best result was achieved with Grounded-SAM.

### Original Image

![IM_00054](https://github.com/jin-eld/fallowdeer/assets/1308196/19a93680-3f65-4c8d-86dc-5d893d53dbe6)

### https://huggingface.co/spaces/IDEA-Research/Grounded-SAM (https://github.com/IDEA-Research/Grounded-Segment-Anything)

![grounded_sam](https://github.com/jin-eld/fallowdeer/assets/1308196/3ce2b2bd-3027-49b4-a78c-0501d0743629)

### https://huggingface.co/spaces/merve/Grounding_DINO_demo

![ground_dino](https://github.com/jin-eld/fallowdeer/assets/1308196/957b3179-7baa-4ea3-8a68-bd72c1443921)

### https://github.com/ultralytics/ultralytics (yolov8n.pt)

![IM_00054_yolov8_scaled](https://github.com/jin-eld/fallowdeer/assets/1308196/41d6cb33-98f9-4e19-b4c9-20beedc4c73c)

### https://segment-anything.com/demo#

![IM_00054_segment_anything](https://github.com/jin-eld/fallowdeer/assets/1308196/14a66c3a-553d-4d22-8224-e757562ce0ec)

### https://dinov2.metademolab.com/demos?category=segmentation

![IM_00054_dinov2](https://github.com/jin-eld/fallowdeer/assets/1308196/b05c9b67-b77f-4b06-af73-1d0f4176109e)

## Deer Face Segmentation

## https://github.com/IDEA-Research/Grounded-Segment-Anything

Running Grounded SAM locally in an attempt to focus on deer faces:

```
python grounded_sam_demo.py   \
    --config GroundingDINO/groundingdino/config/GroundingDINO_SwinT_OGC.py   \
    --grounded_checkpoint groundingdino_swint_ogc.pth   \
    --sam_checkpoint sam_vit_h_4b8939.pth   \
    --input_image ~/intro_thumbnail.jpg   \
    --output_dir "outputs"   \
    --box_threshold 0.3   \
    --text_threshold 0.25   \
    --text_prompt "deer face"   \
    --device "cuda"
```

Original image:
![intro_thumbnail](https://github.com/jin-eld/fallowdeer/assets/1308196/2e4f6665-b607-4b7f-95b7-e43a46efa66f)

Grounded SAM output:
![grounded_sam_output](https://github.com/jin-eld/fallowdeer/assets/1308196/cb9b6ac4-ec8e-485f-80fa-bc1275aba742)

Mask:
![mask](https://github.com/jin-eld/fallowdeer/assets/1308196/59b7d5c7-9937-41d6-8ea2-ee1b990b7718)
