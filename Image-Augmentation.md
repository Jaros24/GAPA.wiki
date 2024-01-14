Performed using `Analysis/Image Augmentation.ipynb`

Use to generate large amounts of fake training data from a limited number of example images

Resulting images are named with the duplication factor iteration on the front, for example:

`run273_image_001.png` $\longrightarrow$ `0run273_image_001.png` `1run273_image_001.png` `2run273_image_001.png`

All important variables for the user are in the first cell, examples of what each variable does are shown below.

# Demonstration of Features
### Original 1680 keV Proton: (run0277_image_126630)
![image](https://github.com/Jaros24/GADGET2/assets/97420997/0f553b70-e25d-458f-8bf9-c633a0c9fb7b)

## No augmentation
track is centered on padplane unless specified otherwise

![image](https://github.com/Jaros24/GADGET2/assets/97420997/3ebb5bbd-176d-4848-890e-e5bcb79a2c86)

## Energy Bar Parameters
`evar = 0.2` Relative error of the energy bar scale, range from 0 to 1

![evar](https://github.com/Jaros24/GADGET2/assets/97420997/2018ab53-6d07-4336-9337-35c629768723)

## Trace Parameters
`trace_scale = 1.5` Width of the trace, set $\ge 1$. horizontal scale is multiplied by random value between 1/trace_scale and trace_scale

![trace_scale](https://github.com/Jaros24/GADGET2/assets/97420997/4c8bbd17-1311-4f85-aa90-0a8aafaadf3b)

`trace_mirror = True` Whether to mirror the trace about the peak

![trace_mirror](https://github.com/Jaros24/GADGET2/assets/97420997/163ebe0f-2003-4505-be19-39ee3810cc71)

`placement_error = 10` How much to vary the centering of the peak of the trace

![placement_error](https://github.com/Jaros24/GADGET2/assets/97420997/8267eb58-8737-463f-84b7-54c80cfc4f9d)

## Padplane Parameters
`track_scale = 1.5` rescale track from 1/track_scale to track_scale

![track_scale](https://github.com/Jaros24/GADGET2/assets/97420997/9e35478f-c55f-4a27-b1c5-2da7acd703eb)

`track_blur = 2` Maximum magnitude of Gaussian blur applied to track

![track_blur](https://github.com/Jaros24/GADGET2/assets/97420997/8d441df1-59c8-4027-b9eb-95fe647ed0d7)

`noise_track = 0.3` Directly add noise to track, up to noise_track * track standard deviation in magnitude

![noise_track](https://github.com/Jaros24/GADGET2/assets/97420997/a0f8a7ff-294e-4862-bfe7-6a41b95f25a2)

`track_edge = 1` and `edge_noise = 1` High probability/magnitude edge noise up to 1 pad away from track

![edge_noise 11](https://github.com/Jaros24/GADGET2/assets/97420997/d8bcca04-f48a-4e12-9f67-19dbd1f9be21)

`track_edge = 4` and `edge_noise = 1` High probability/magnitude edge noise up to 4 pads away from track

![edge_noise 41](https://github.com/Jaros24/GADGET2/assets/97420997/db5e39b0-9fd1-40df-b1d0-4f19b38e540f)

`track_edge = 4` and `edge_noise = 0.5` Lower probability / magnitude edge noise up to 4 pads away from track

![edge_noise 45](https://github.com/Jaros24/GADGET2/assets/97420997/41aa9b49-36b5-4cd3-88e3-41d2af8347ad)

`location_shuffle = True` and `veto_radius = 66.809`
Place track randomly on padplane, veto radius set to realistic value

![location_shuffle 66](https://github.com/Jaros24/GADGET2/assets/97420997/b5582de1-503e-451b-87e5-46d63f1832ee)

`location_shuffle = True` and `veto_radius = 72`
Place track anywhere on padplane

![location_shuffle 72](https://github.com/Jaros24/GADGET2/assets/97420997/f214cbf6-8a19-455a-8748-ccd78fc0d23f)

`max_iters = 100` Number of iterations to look for valid location to place augmented track on padplane with `location_shuffle = True`

`rotate_track = True`

![rotate_track](https://github.com/Jaros24/GADGET2/assets/97420997/6dfbd3bb-bc29-4887-aea9-808d1b50e53b)

`mirror_track = True`

![mirror_track](https://github.com/Jaros24/GADGET2/assets/97420997/bbf6f62e-8863-447c-811c-5e597574c39b)

## All Augmentation Features Enabled
![full](https://github.com/Jaros24/GADGET2/assets/97420997/b5cd2b5e-8168-414d-bf46-7e2450009ff1)
