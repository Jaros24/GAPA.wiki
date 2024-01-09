Performed using `Analysis/Image Augmentation.ipynb`

Use to generate large amounts of fake training data from a limited number of example images

All important variables for the user are in the second cell, comments should do a decent job explaining what each feature does

```
image_dir = '/mnt/analysis/e17023/Adam/GADGET2/Output/images/' # directory of original images
output_dir = '/mnt/analysis/e17023/Adam/GADGET2/Output/aug_images/' # directory to save augmented images
duplication_factor = 2 # number of times to duplicate each image
trace_scale = 1.25 # scale trace randomly between 1/trace_scale and trace_scale (1 is no scaling)
trace_fuzz = 0.75 # pixel cutoff for defining the bounds of the trace (between 0 and 1)
track_scale = 1.1 # scale track randomly between 1/track_scale and track_scale (1 is no scaling)
track_blur = 0 # blur track by a random amount between 0 and track_blur times (0 is no blur)
evar = 0.1 # error of the energy bar (between 0 and 1)
```

***

Each region of the image is augmented separately, so it is easy to enable / disable augmentation of each part by commenting out certain lines in the final cell.

```
image = aug_padplane(image) # augment padplane
image = aug_trace(image) # augment trace
image = aug_ebar(image) # augment energy bar
```

Resulting images are named with the duplication factor iteration on the front, for example:

`run273_image_001.png` $\longrightarrow$ `0run273_image_001.png` `1run273_image_001.png` `2run273_image_001.png`