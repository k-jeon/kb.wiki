https://developer.nvidia.com/cuda-toolkit

> The NVIDIA® CUDA® Toolkit provides a development environment for creating high performance GPU-accelerated applications. With the CUDA Toolkit, you can develop, optimize, and deploy your applications on GPU-accelerated embedded systems, desktop workstations, enterprise data centers, cloud-based platforms and HPC supercomputers. The toolkit includes GPU-accelerated libraries, debugging and optimization tools, a C/C++ compiler, and a runtime library to deploy your application.

> Using built-in capabilities for distributing computations across multi-GPU configurations, scientists and researchers can develop applications that scale from single GPU workstations to cloud installations with thousands of GPUs.

https://developer.nvidia.com/blog/even-easier-introduction-cuda/

> CUDA C++ is just one of the ways you can create massively parallel applications with CUDA. It lets you use the powerful C++ programming language to develop high performance algorithms accelerated by thousands of parallel threads running on GPUs. Many developers have accelerated their computation- and bandwidth-hungry applications this way, including the libraries and frameworks that underpin the ongoing revolution in artificial intelligence known as [Deep Learning](https://developer.nvidia.com/deep-learning).

## 설치하기

Linux 기준으로도 여러가지 방법이 있는데, 서버 업체에서는 `run` 파일을 이용한 방법을 추천한다. 2022년 12월 11일 현재, CUDA 12.0 이 나와 있으나, DeepStream 을 실행할 수 있는 가장 낮은 버전인 11.7을 일단 설치하도록 한다. 필요한 기능이 있다면 그때 다시 더 높은 버전을 설치하는 것이 좋을 것 같다.

```
wget https://developer.download.nvidia.com/compute/cuda/11.7.1/local_installers/cuda_11.7.1_515.65.01_linux.run
```

설치 방법은 [NVIDIA의 공식 문서](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)를 참고한다.


### Uninstall previous version

서버가 배달되기 전에 이미 CUDA 설치가 되어 있을 것이다. 따라서 원래 있던 것은 먼저 삭제해야한다.

기존 CUDA를 삭제한다.

```
sudo /usr/local/cuda-X.Y/bin/cuda-uninstaller
```

디바이스 드라이버를 삭제한다.

```
sudo nvidia-uninstall
```

기존에 설치되어 있는 것이 Ubuntu 패키지 매니저로 설치되었다면 다음과 같이 삭제할 수 있다.

```
sudo apt-get --purge remove <package_name>          # Ubuntu
```


