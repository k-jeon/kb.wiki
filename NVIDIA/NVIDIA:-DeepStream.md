## What is NVIDIA DeepStream?

> There are billions of cameras and sensors worldwide, capturing an abundance of data that can be used to generate business insights, unlock process efficiencies, and improve revenue streams. Whether it’s at a traffic intersection to reduce vehicle congestion, health and safety monitoring at hospitals, surveying retail aisles for better customer satisfaction, sports analytics, or at a manufacturing facility to detect component defects, every application demands reliable, real-time Intelligent Video Analytics (IVA). NVIDIA’s DeepStream SDK is a complete streaming analytics toolkit based on GStreamer for AI-based multi-sensor processing, video, audio, and image understanding. It’s ideal for vision AI developers, software partners, startups, and OEMs building IVA apps and services. Developers can now create stream processing pipelines that incorporate neural networks and other complex processing tasks such as tracking, video encoding/decoding, and video rendering. DeepStream pipelines enable real-time analytics on video, image, and sensor data.

### Installation

Follow the instruction for [dGPU Setup for Ubuntu](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Quickstart.html#dgpu-setup-for-ubuntu)

* [x] Install dependencies
    ```
    sudo apt install \
    libssl1.1 \
    libgstreamer1.0-0 \
    gstreamer1.0-tools \
    gstreamer1.0-plugins-good \
    gstreamer1.0-plugins-bad \
    gstreamer1.0-plugins-ugly \
    gstreamer1.0-libav \
    libgstreamer-plugins-base1.0-dev \
    libgstrtspserver-1.0-0 \
    libjansson4 \
    libyaml-cpp-dev \
    gcc \
    make \
    git \
    python3
    ```
* [x] Install CUDA toolkit
  - 다음과 같이 설치한다. 설치할 컴포넌트들을 선택할 수 있는 화면이 나오는데, 이 때 Driver는 이미 설치되어 있으므로 선택을 해제해야 한다.
    ```
    wget https://developer.download.nvidia.com/compute/cuda/11.7.1/local_installers/cuda_11.7.1_515.65.01_linux.run
    sudo sh ./cuda_11.7.1_515.65.01_linux.run
    ===========
    = Summary =
    ===========

    Driver:   Not Selected
    Toolkit:  Installed in /usr/local/cuda-11.7/

    Please make sure that
    -   PATH includes /usr/local/cuda-11.7/bin
    -   LD_LIBRARY_PATH includes /usr/local/cuda-11.7/lib64, or, add /usr/local/cuda-11.7/lib64 to /etc/ld.so.conf and run ldconfig as root

    To uninstall the CUDA Toolkit, run cuda-uninstaller in /usr/local/cuda-11.7/bin
    ***WARNING: Incomplete installation! This installation did not install the CUDA Driver. A driver of version at least 515.00 is required for CUDA 11.7 functionality to work.
    To install the driver using this installer, run the following command, replacing <CudaInstaller> with the name of this run file:
        sudo <CudaInstaller>.run --silent --driver

    Logfile is /var/log/cuda-installer.log
    ```

* [x] Install TensorRT 8.4.x
  - [Download TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/install-guide/index.html#downloading)
  ```
  os="ubuntu2004"
  tag="cuda11.6-trt8.4.2.4-ga-20220720"
  sudo dpkg -i nv-tensorrt-repo-${os}-${tag}_1-1_amd64.deb
  sudo apt-key add /var/nv-tensorrt-repo-${os}-${tag}/*.pub

  sudo apt-get update
  sudo apt-get install tensorrt

  python3 -m pip install numpy
  sudo apt-get install python3-libnvinfer-dev

  # TensorFlow
  python3 -m pip install protobuf
  sudo apt-get install uff-converter-tf

  # If you would like to run the samples that require ONNX `graphsurgeon` or
  # use the Python module for your own project, run:
  python3 -m pip install numpy onnx
  sudo apt-get install onnx-graphsurgeon
  ```
* [x] Install DeepStream 6.1.1 ([Download .deb](https://developer.nvidia.com/deepstream-6.1_6.1.1-1_amd64.deb)) 


### Sample Applications

* Let's go to [DeepStream Python Apps](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps)

