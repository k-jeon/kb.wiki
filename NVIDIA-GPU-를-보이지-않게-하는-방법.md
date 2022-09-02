NVIDIA GPU 카드 하나가 문제가 생겨서, 다른 카드는 정상임에도 불구하고 `nvidia-smi` 를 사용할 수 없다든가, NVIDIA GPU를 사용하는 docker container를 실행할 수 없는 문제가 발생하여 찾아본 방법들이다.
 
## PCI device 를 제거하는 방법

```
echo 1 > /sys/bus/pci/devices/0000:XX:00.0/remove
```

> where XX is the address shown as the bus id in nvidia-smi. If that works, then you could drop it into rc.local or its systemd equivalent to remove it after boot

### References
 
* https://forums.developer.nvidia.com/t/how-to-disable-one-of-the-gpus/37356/12


하지만 이미 GPU가 정상이 아닌 상태이기 때문에 의도대로 작동하지는 않는다. usage count 가 non-zero 인 상태에서 디바이스를 제거할 수 없다는 에러가 발생한다.

> Sep  2 10:13:02 dev-02 kernel: [74052.860627] NVRM: Attempting to remove minor device 0 with non-zero usage count!

## 환경변수 이용



`CUDA_VISIBLE_DEVICES` 를 사용. 예를 들어 `CUDA_VISIBLE_DEVICES=0,1,3` 하면 2번 GPU는 보이지 않게 할 수 있다는 것인데... 

```
(neubla) kyungho.jeon@/workspace/dev export CUDA_VISIBLE_DEVICES=0,1,2
(neubla) kyungho.jeon@/workspace/dev python
Python 3.8.10 (default, Jun 22 2022, 20:18:18)
[GCC 9.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import torch
>>> torch.cuda.device_count()
3
(neubla) kyungho.jeon@/workspace/dev export CUDA_VISIBLE_DEVICES=0,1
(neubla) kyungho.jeon@/workspace/dev python
Python 3.8.10 (default, Jun 22 2022, 20:18:18)
[GCC 9.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import torch
>>> torch.cuda.device_count()
2
```

`CUDA_VISIBLE_DEVICES` 설정에 따라 `device_count()`의 결과가 다르다. **하지만 역시 GPU 카드가 정상이 아닐 때에는 작동하지 않는다.**

### References

* https://developer.nvidia.com/blog/cuda-pro-tip-control-gpu-visibility-cuda_visible_devices/
* https://kyumdoctor.co.kr/18

## TODO

* [ ] 제목을 어떻게 좀 잘 고쳐보자