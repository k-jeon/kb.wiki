> Triton Inference Server is an open source inference serving software that streamlines AI inferencing. Triton enables teams to deploy any AI model from multiple deep learning and machine learning frameworks, including TensorRT, TensorFlow, PyTorch, ONNX, OpenVINO, Python, RAPIDS FIL, and more. Triton supports inference across cloud, data center, edge and embedded devices on NVIDIA GPUs, x86 and ARM CPU, or AWS Inferentia. Triton delivers optimized performance for many query types, including real time, batched, ensembles and audio/video streaming.

* 딥러닝 및 머신러닝 프레임워크로부터 만들어진 AI 모델들을 deploy 하는 것
  - TensorRT (NVIDIA), TensorFlow, PyTorch, ONNX, OpenVINO (Intel), Python, RAPIDS FIL (NVIDIA) 등 지원
* Cloud, data center, edge, 임베디드 등 다양한 환경의 inference에서 사용할 수 있다
* NVIDIA GPU 뿐 아니라 x86/ARM CPU, AWS Inferentia 역시 지원

## Backend API

> A Triton *backend* is the implementation that executes a model. A backend can be a wrapper around a deep-learning framework, like PyTorch, TensorFlow, TensorRT or ONNX Runtime. Or a backend can be custom C/C++ logic performing any operation (for example, image pre-processing).

### References

* https://github.com/triton-inference-server/backend


## Deployment

### Quickstart

First, clone the repository to a local machine (where you have `helm` installed). Then, execute the following commands:

Install helm

```
$ curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
$ chmod 700 get_helm.sh
$ ./get_helm.sh
```

Deploy Triton with settings:

```
helm install neubla-vision ./deploy/k8s-onprem
```

### References

* https://github.com/triton-inference-server/server/tree/main/deploy/k8s-onprem
