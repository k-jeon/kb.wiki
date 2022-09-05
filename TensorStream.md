https://tensorstream.argus-ai.com/#pytorch-example

TensorStream is a C++ library for real-time video streams (e.g., RTMP) decoding to [CUDA](https://github.com/k-jeon/kb/wiki/CUDA) memory which supports some additional features:
* CUDA memory conversion to ATen Tensor for using it via Python in PyTorch Deep Learning models
* Detecting basic video stream issues related to frames reordering/loss
* Video Post Processing (VPP) operations: downscaling/upscaling, crops, color conversions, etc.

Simple example how to use TensorStream for deep learning tasks:

```python
from tensor_stream import TensorStreamConverter, FourCC, Planes

reader = TensorStreamConverter("rtmp://127.0.0.1/live", cuda_device=0)
reader.initialize()
reader.start()

while need_predictions:
    # read the latest available frame from the stream
    tensor = reader.read(pixel_format=FourCC.BGR24,
                         width=256,                # resize to 256x256 px
                         height=256,
                         normalization=True,       # normalize to range [0, 1]
                         planes_pos=Planes.PLANAR) # dimension order [C, H, W]

    # tensor dtype is torch.float32, device is 'cuda:0', shape is (3, 256, 256)
    prediction = model(tensor.unsqueeze(0))
```

* Initialize tensor stream with a video (e.g., a local file or a network video stream) and start reading it in a separate process
* Get the latest available frame from the stream and make a prediction

Note: All tasks inside TensorStream processed on a GPU, so the output tensor is also located on the GPU.


