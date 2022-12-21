## What is NVIDIA DeepStream?

> There are billions of cameras and sensors worldwide, capturing an abundance of data that can be used to generate business insights, unlock process efficiencies, and improve revenue streams. Whether it’s at a traffic intersection to reduce vehicle congestion, health and safety monitoring at hospitals, surveying retail aisles for better customer satisfaction, sports analytics, or at a manufacturing facility to detect component defects, every application demands reliable, real-time Intelligent Video Analytics (IVA). NVIDIA’s DeepStream SDK is a complete streaming analytics toolkit based on GStreamer for AI-based multi-sensor processing, video, audio, and image understanding. It’s ideal for vision AI developers, software partners, startups, and OEMs building IVA apps and services. Developers can now create stream processing pipelines that incorporate neural networks and other complex processing tasks such as tracking, video encoding/decoding, and video rendering. DeepStream pipelines enable real-time analytics on video, image, and sensor data.

### Installation

#### Prerequisites

* NVIDIA driver 515.65.01 or later
* TensorRT 8.4.1.5 or later

서버 환경보다는 IoT, Embedded를 가정한 것 같다. container 를 만드는 것이 좋을 것 같다. (NGC에 컨테이너로 만들어 둔 것도 있었던 것으로 기억)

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

* [DeepStream Python Apps](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps)
  - `sudo apt install python-gi-dev`
  - Installing the bindings
    - `pip3 install ./pyds-1.1.4-py3-none*.whl`
  - `git clone git@github.com:NVIDIA-AI-IOT/deepstream_python_apps.git`
  - `git submodule update --init`
    ```
    cd apps/deepstream-test1
    python3 deepstream_test_1.py <input .h264 file>
    ```
  - DeepStream이 IOT 솔루션이여서인지, DeepStream이 설치된 위치 아래에 예제 코드가 위치하는 것을 가정하고 있음
    - `/opt/nvidia/deepstream/deepstream/sources` 아래에 위의 app 예제 repo를 clone해야 함
    - pretrained model의 위치 때문인 것 같은데, 왜 config로 뺄 수 없는 것일까?
      - 각 예제 app 의 디렉토리에 가면 config 파일이 있고, 거기에 model에 대한 경로가 있다
```
WARNING: ../nvdsinfer/nvdsinfer_model_builder.cpp:1454 Serialize engine failed because of file path: /opt/nvidia/deepstream/deepstream-6.1/samples/models/Primary_Detector/resnet10.caffemodel_b1_gpu0_int8.engine opened error
0:00:22.693525129 885645      0x34f0d50 WARN                 nvinfer gstnvinfer.cpp:643:gst_nvinfer_logger:<primary-inference> NvDsInferContext[UID 1]: Warning from NvDsInferContextImpl::buildModel() <nvdsinfer_context_impl.cpp:1950> [UID = 1]: failed to serialize cude engine to file: /opt/nvidia/deepstream/deepstream-6.1/samples/models/Primary_Detector/resnet10.caffemodel_b1_gpu0_int8.engine
INFO: ../nvdsinfer/nvdsinfer_model_builder.cpp:610 [Implicit Engine Info]: layers num: 3
0   INPUT  kFLOAT input_1         3x368x640
1   OUTPUT kFLOAT conv2d_bbox     16x23x40
2   OUTPUT kFLOAT conv2d_cov/Sigmoid 4x23x40

0:00:22.749075330 885645      0x34f0d50 INFO                 nvinfer gstnvinfer_impl.cpp:328:notifyLoadModelStatus:<primary-inference> [UID 1]: Load new model:dstest1_pgie_config.txt sucessfully
Frame Number=0 Number of Objects=7 Vehicle_count=5 Person_count=0
0:00:22.876109650 885645      0x25266a0 WARN                 nvinfer gstnvinfer.cpp:2300:gst_nvinfer_output_loop:<primary-inference> error: Internal data stream error.
0:00:22.876119169 885645      0x25266a0 WARN                 nvinfer gstnvinfer.cpp:2300:gst_nvinfer_output_loop:<primary-inference> error: streaming stopped, reason not-negotiated (-4)
Error: gst-stream-error-quark: Internal data stream error. (1): gstnvinfer.cpp(2300): gst_nvinfer_output_loop (): /GstPipeline:pipeline0/GstNvInfer:primary-inference:
streaming stopped, reason not-negotiated (-4)
Frame Number=1 Number of Objects=7 Vehicle_count=5 Person_count=0
```

#### RTSP-in, RTSP-out

RTSP 입력을 받아 추론 결과를 (입힌 영상을) 다시 RTSP 로 내보내는 예제이다. 소스코드와 설명은 [여기](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps/tree/master/apps/deepstream-rtsp-in-rtsp-out)에 있다. 


> This sample app specifically includes following:
>   - Accepts RTSP stream as input and gives out inference as RTSP stream
>   - User can choose NVInfer and NVInferserver as GPU inference engine

> If NVInferserver is selected then:
>   1. Uses SSD neural network running on Triton Inference Server
>   2. Selects custom post-processing in the Triton Inference Server config file
>   3. Parsees the inference output into bounding boxes
>   4. Performs post-processing on the generated boxes with NMS (Non-maximum Supporession)
>   5. Adds detected objects into the pipeline metadata for downstream processing 
>   6. Encodes OSD output and shows visual output over RTSP

여기서 NVInferserver란... [`Gst-nvinferserver`](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_plugin_gst-nvinferserver.html) plugin 이다. 

### Running DeepStream as a Container

https://catalog.ngc.nvidia.com/orgs/nvidia/containers/deepstream

#### Prerequisites

1. nvidia-docker
2. NVIDIA display driver version 515.65+

#### Pull the container

#### Run the container

To run the container

1. Allow external applications to connect to the host's X display:
    ```
    xhost +
    ```
2. Run the docker container (use the desired container tag in the command line below):

    ```
    docker run --gpus all -it --rm --net=host --privileged \
        -v /tmp/.X11-unix:/tmp/.X11-unix \
        -v /home/kyungho.jeon/.Xauthority:/root/.Xauthority \
        -v /home/kyungho.jeon/git/nvidia/deepstream_python_apps:/opt/nvidia/deepstream/deepstream-6.1/sources/deepstream_python_apps \
        -p 0.0.0.0:8554:8554 \
        -e DISPLAY=$DISPLAY \
        -w /opt/nvidia/deepstream/deepstream-6.1 nvcr.io/nvidia/deepstream:6.1.1-samples
    ```

    ```
    docker run --gpus all -it --rm --privileged \
        -v /tmp/.X11-unix:/tmp/.X11-unix \
        -v /home/kyungho.jeon/.Xauthority:/root/.Xauthority \
        -p 0.0.0.0:28554:8554 \
        -e DISPLAY=$DISPLAY \
        -w /opt/nvidia/deepstream/deepstream-6.1 deepstream:6.1.1-neubla
    ```
    Note that the command mounts the host's X11 display in the guest filesystem to render output videos.

    For the list of containers, please see [A Docker Container for dGPU](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_docker_containers.html#a-docker-container-for-dgpu)

3. Additional Installations to use all DeepStreamSDK Features within the docker container.

  ```
  /opt/nvidia/deepstream/deepstream/user_additional_install.sh
  ```


```
python3 deepstream_test1_rtsp_in_rtsp_out.py \
  -i rtsp://neubla-cctv-0000-0001:rhdxhd13@192.168.0.117:554/stream1 \
  -g nvinfer
```

dev-00 에서

```
vlc rtsp://192.168.0.142:28554/ds-test --no-audio
```

```
# /opt/nvidia/deepstream/deepstream-6.1/sources/deepstream_python_apps/apps/deepstream-rtsp-in-rtsp-out
python3 deepstream_test1_rtsp_in_rtsp_out.py   -i rtsp://neubla-cctv-0000-0003:rhdxhd13@192.168.0.25:554/stream1  -g nvinfer
```
