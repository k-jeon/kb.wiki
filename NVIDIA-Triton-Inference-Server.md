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

## Test

Model이 Deploy 되었다면 `curl` 을 이용하여 상태를 확인할 수 있다. Triton Inference Serve는 [predict API v2](https://github.com/kserve/kserve/blob/master/docs/predict-api/v2/required_api.md)를 따른다.

서버가 살아있는지:

```
curl ${REMOTE_HOST}:${REMOTE_PORT}/v2/health/live
curl ${REMOTE_HOST}:${REMOTE_PORT}/v2/health/ready
```

모델의 상태는:

```
curl ${REMOTE_HOST}:${REMOTE_PORT}/v2/models/${MODEL_NAME}[/versions/${MODEL_VERSION}]/ready
```

`200 OK` 가 오면 정상.

모델의 metadata는:

```
curl ${REMOTE_HOST}:${REMOTE_PORT}/v2/model/${MODEL_NAME}[/versions/${MODEL_VERSION}]
```

`curl` 대신 [httpie](https://httpie.io/) 를 사용하면 더 보기 좋은 결과를 볼 수 있다.