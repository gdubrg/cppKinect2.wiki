# cppKinect2
A very **user-friendly** way to use Kinect One with **C++**

***

**How to use:**
1. Import all files (.cpp, .h) in your project. _Acquisitionkinect2_ is the acquisition from Microsoft Kinect One, _frameset.h_ is the container for all data extracted from the device.
2. Create a loop and call the method `getframe(frameset)`, using as parameter an instance of frameset.h
3. Get the data from the frameset
4. That's all!


***

**Data inside frameset**:
* Kinect version (`int kinectVersion`)
* RGB (`cv::Mat RGB`)
* Depth with skeleton (`cv::Mat depth`)
* Depth without skeleton 3 channels (`cv::Mat depthWithoutSkeleton`)
* Depth without skeleton 1 channels (`cv::Mat depthWithoutSkeleton1ch`)
* Joint Real (`std::vector<tripletPoint> bodyJoint`)
* Joint RGB (`std::vector<tripletPoint> bodyJointRGB`)
* Joint Depth (`std::vector<tripletPoint> bodyJointDepth`)
* Head Pitch (`int pitch`)
* Head Roll (`int roll`)
* Head Yaw (`int yaw`)

***

**Skeleton Joint names:**
`enum jointNames{`
    `FS_head,`
    `FS_neck,`
    `FS_shoulderCenter,`
    `FS_spineShoulder,`
    `FS_shoulderRight,`
    `FS_elbowRight,`
    `FS_wristRight,`
    `FS_handRight,`
    `FS_thumbRight,`
    `FS_shoulderLeft,`
    `FS_elbowLeft,`
    `FS_wristLeft,`
    `FS_handLeft,`
    `FS_thumbLeft,`
    `FS_spineMid,`
    `FS_spine,`
    `FS_spineBase,`
    `FS_hipCenter,`
    `FS_hipRight,`
    `FS_kneeRight,`
    `FS_ankleRight,`
    `FS_footRight,`
    `FS_hipLeft,`
    `FS_kneeLeft,`
    `FS_ankleLeft,`
    `FS_footLeft,`
    `FS_handTipRight,`
    `FS_handTipLeft`
`};`


***


**Prerequisites:**
- Opencv
- Microsoft Kinect SDK (v2.0)