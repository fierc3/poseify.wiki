# Prerequisites

## Installer Script
There is a installer script vp3d_installer.ps1 that will install all dependencies and programs required for the VideoPose3D and Detectron2 part of this Project to function. 

This Script should be run in the location it resides in when the repo is pulled. VideoPose3D will be installed in that place by the script.

If desired installation paths can be changed in the file itself. The script will prompt the user for every installation separately, so installing individual components can be skipped.

## Required Programs

Python 3.7.9 is recommended, anything below or above is not guaranteed to work without changing the code from VideoPose3D and Detectron2. 

git needs to be installed and added to PATH Variable (windows only) for pip to be able to install Detectron2

MSBuildTools(C++) or GCC and G++ are required to build Detectron2

The Pretrained Model for VideoPose3D (https://dl.fbaipublicfiles.com/video-pose-3d/pretrained_h36m_detectron_coco.bin)

In the Repo is a requirements.txt that contains all required pip packages by Detectron2 and VideoPose3D.

Detectron2D can be installed with pip install git+https://github.com/facebookresearch/detectron2.git

Note that a virtual environment is not recommended, as it will lead to problems with subprocesses.

# Processing Script
The estimate_pose.py script can be called from the command line.

## Arguments
This Script takes the following arguments:
```
--dir (string): the input directory where the video file is located 
(example: C:\Uploads\ or relative path video_input)

--user-id (string): the user id encoded folder (see -> Datastructure) 
(example: user_1234)

--guid (string): the encoded unique id of the video to be processed
(example: video_8765)

--file-ext (string): the file extension of the video
(example: mp4)

(dir, user_id, guid, file-ext will be concatenated to find the file at dir/user_id/guid.file-ext)
(example: C:\Uploads\user_1234\video_8765.mp4)

--new-file-ext (string): if given, ffmpeg will convert the video to this extension
(example: webm)

--scale-fps (boolean): if True, ffmpeg will interpolate the video to 50fps because the model has been trained on 50fps recordings, for the most consistent results
```
## Estimation
First the script will convert the input to the desired file extension and interpolate the fps (if arguments are given). 

Detectron2 will then extract 2D keypoints from the input and save them in a file next to the input, with the same name but suffix _detectron_result.

From this result VideoPose3D will do some preprocessing on the keypoints.

After the preprocessing VideoPose3D will generate a estimation of the joint positions and save them to a file next to the input, with the same name but suffix _estimation_result.



