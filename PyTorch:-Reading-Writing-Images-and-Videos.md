https://pytorch.org/vision/stable/io.html

> The `torchvision.io` package provides functions for performing IO operations. They are currently specific to reading and writing video and images.


* `read_video(filename[,start_pts, end_pts, ...])` Reads a video from a file, returning both the video frames as well as the audio frames
* `read_video_timestamps(filename[,pts_unit])` List the video frames timestamps
* `write_video(filename,video_array,fps[,...])` Write a 4d tensor in `[T, H, W, C]` format in a video file

### Fine-grained video API

In addition to the `read_video` function, we provide a high-performance lower-level API for more fine-grained control compared to the `read_video` function. It does all this whilst fully supporting torchscript.

* [`VideoReader`](https://pytorch.org/vision/stable/generated/torchvision.io.VideoReader.html#torchvision.io.VideoReader)

Example of inspecting a video:

```python
import torchvision
video_path = "path to a test video"
# Constructor allocates memory and a threaded decoder
# instance per video. At the moment it takes two arguments:
# path to the video file, and a wanted stream.
reader = torchvision.io.VideoReader(video_path, "video")

# The information about the video can be retrieved using the
# `get_metadata()` method. It returns a dictionary for every stream, with
# duration and other relevant metadata (often frame rate)
reader_md = reader.get_metadata()

# metadata is structured as a dict of dicts with following structure
# {"stream_type": {"attribute": [attribute per stream]}}
#
# following would print out the list of frame rates for every present video stream
print(reader_md["video"]["fps"])

# we explicitly select the stream we would like to operate on. In
# the constructor we select a default video stream, but
# in practice, we can set whichever stream we would like
video.set_current_stream("video:0")
```
