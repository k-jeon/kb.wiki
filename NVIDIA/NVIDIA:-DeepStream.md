## What is NVIDIA DeepStream?

> There are billions of cameras and sensors worldwide, capturing an abundance of data that can be used to generate business insights, unlock process efficiencies, and improve revenue streams. Whether it’s at a traffic intersection to reduce vehicle congestion, health and safety monitoring at hospitals, surveying retail aisles for better customer satisfaction, sports analytics, or at a manufacturing facility to detect component defects, every application demands reliable, real-time Intelligent Video Analytics (IVA). NVIDIA’s DeepStream SDK is a complete streaming analytics toolkit based on GStreamer for AI-based multi-sensor processing, video, audio, and image understanding. It’s ideal for vision AI developers, software partners, startups, and OEMs building IVA apps and services. Developers can now create stream processing pipelines that incorporate neural networks and other complex processing tasks such as tracking, video encoding/decoding, and video rendering. DeepStream pipelines enable real-time analytics on video, image, and sensor data.

### Installation

* Click **Download DeepStream** on [Get Started with NVIDIA DeepStream SDK](https://developer.nvidia.com/deepstream-getting-started)
* [Download .deb](https://developer.nvidia.com/deepstream-6.1_6.1.1-1_amd64.deb)


```
kyungho.jeon@dev-00:~/Downloads$ sudo dpkg -i deepstream-6.1_6.1.1-1_amd64.deb
[sudo] password for kyungho.jeon:
Selecting previously unselected package deepstream-6.1.
(Reading database ... 269433 files and directories currently installed.)
Preparing to unpack deepstream-6.1_6.1.1-1_amd64.deb ...
Unpacking deepstream-6.1 (6.1.1-1) ...
dpkg: dependency problems prevent configuration of deepstream-6.1:
 deepstream-6.1 depends on cuda-cudart-11-7; however:
  Package cuda-cudart-11-7 is not installed.
 deepstream-6.1 depends on cuda-cudart-dev-11-7; however:
  Package cuda-cudart-dev-11-7 is not installed.
 deepstream-6.1 depends on libnpp-11-7; however:
  Package libnpp-11-7 is not installed.
 deepstream-6.1 depends on libnpp-dev-11-7; however:
  Package libnpp-dev-11-7 is not installed.
 deepstream-6.1 depends on libgstreamer1.0-dev (>= 1.14.1); however:
  Package libgstreamer1.0-dev is not installed.
 deepstream-6.1 depends on libgstreamer-plugins-base1.0-dev (>= 1.14.1); however:
  Package libgstreamer-plugins-base1.0-dev is not installed.
 deepstream-6.1 depends on libnvinfer8 (>= 8.0.0); however:
  Package libnvinfer8 is not installed.
 deepstream-6.1 depends on libnvinfer-dev (>= 8.0.0); however:
  Package libnvinfer-dev is not installed.
 deepstream-6.1 depends on libnvparsers8 (>= 8.0.0); however:
  Package libnvparsers8 is not installed.
 deepstream-6.1 depends on libnvparsers-dev (>= 8.0.0); however:
  Package libnvparsers-dev is not installed.
 deepstream-6.1 depends on libnvonnxparsers8 (>= 8.0.0); however:
  Package libnvonnxparsers8 is not installed.
 deepstream-6.1 depends on libnvonnxparsers-dev (>= 8.0.0); however:
  Package libnvonnxparsers-dev is not installed.
 deepstream-6.1 depends on libnvinfer-plugin8 (>= 8.0.0); however:
  Package libnvinfer-plugin8 is not installed.
 deepstream-6.1 depends on libnvinfer-plugin-dev (>= 8.0.0); however:
  Package libnvinfer-plugin-dev is not installed.
 deepstream-6.1 depends on libyaml-cpp-dev (>= 0.6.2); however:
  Package libyaml-cpp-dev is not installed.

dpkg: error processing package deepstream-6.1 (--install):
 dependency problems - leaving unconfigured
Errors were encountered while processing:
 deepstream-6.1
```


### Sample Applications

* Let's go to [DeepStream Python Apps](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps)

