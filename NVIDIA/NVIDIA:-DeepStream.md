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

The Gst-nvinferserver plugin does inferencing on input data using NVIDIA Triton Inference Server Release 2.24 and NGC Container 22.07 for both Jetson and dGPU on x86. Refer to the following [README](https://github.com/triton-inference-server/server/blob/r22.07/README.md). The plugin accepts batched `NV12/RGBA` buffers from upstream. The NvDsBatchMeta structure must already be attached to the Gst Buffers. The low-level library (libnvds_infer_server) operates on any of NV12 or RGBA buffers. The Gst-nvinferserver plugin passes the input batched buffers to the low-level library and waits for the results to be available. Meanwhile, it keeps queueing input buffers to the low-level library as they are received. Once the results are available from the low-leve library, the plugin translates and attaches the results back in to Gst-buffer for downstream plugins. The low-level library preprocesses the transformed frames (performs color conversion and scaling, normalization and mean substraction) and produces final `FP32/FP16/INT8/UINT8/INT16/UINT16/INT32 RGB/BGR/GRAY planr/` packed data which is passed to the Triton for inferencing. The output type generated by the low-level library depends on the network type.

The pre-processing function is:

```
y = netscalefactor * (x - mean)
```

where:

* `x` is the input pixel value. It is an uint8 with range [0,255].
* `mean` is the corresponding mean value, read either from the mean file or as offsets[c],
  where c is the channel to which the input pixel belongs, and offsets is the array specified in the configuration file. It is a float.
* `netscalefactor` is the pixel scaling factor specified in the configuration file. It is a float.
* `y` is the corresponding output pixel value. It can be of type `float / half / int8 / uint8 / int16 / uint16 / int32 / uint32`.

Take specific example for uint8 to int8 conversion. Set `netscalefactor = 1.0` and `mean = [128, 128, 128]. Then the function looks like:

```
y = (1.0) * (x - 128)
```

Gst-nvinferserver currently works on the following type of networks:

* Multi-class object detection
* Multi-label classification
* Segmentation

The Gst-nvinfer plugin can work in two modes:

* Primary mode: Operates on full frames
* Secondary mode: Operates on objects added in the metadata by upstream components

When the plugin is operating as a secondary classifier in async mode along with the tracker, it tries to improve performance by avoiding re-inferencing on the same objects in every frame. It does this by caching the classification output in a map with the object's unique ID as the key. The object is inferred upon only when it is first seen in a frame (based on its object ID) or when the size (bounding box area) of the object increased by 20% or more. This optimization is possible only when the tracker is added as an upstream element.

