[X2Go](https://wiki.x2go.org/doku.php/start) 는 Windows 의 원격데스크탑과 비슷한 역할을
하는 소프트웨어로, 원격 리눅스 서버의 그래픽 환경을 Windows PC나 macOS 환경에서 사용하기 위해 사용할
수 있다. VNC 보다 더 낮은 network bandwidth를 사용한다고 한다.

## Installation

### Client

#### macOS

* [XQuartz](https://www.xquartz.org/)를 설치한다
* X2Go client를 설치한다: `brew install --cask x2goclient`

### Server

GNOME 을 사용하려고 하면 진행이 되지 않았었다. [xfce](https://linuxconfig.org/install-xfce-xubuntu-desktop-on-ubuntu-20-04-focal-fossa-linux) 를 설치하니까 잘 된다.

```
sudo apt-get install xfce4
```

Default display manager를 선택하라는 화면이 나오는데, `lightdm`을 선택한다.


X2Go 서버 설치 (Ubuntu):

```
sudo apt-get install x2goserver x2goserver-xsession
```
([x2goserver](https://wiki.x2go.org/doku.php/doc:installation:x2goserver) 설치 방법을 참고할 것.)

IAP tunneling 으로 ssh 접속할 수 있는 GCP Compute Engine Instance에 연결할 때:

아래 명령을 치면, 어떻게 ssh 명령을 만들 수 있는지 알려준다.

```
gcloud compute ssh --zone <ZONE> <INSTANCE_NAME>  --tunnel-through-iap --project <PROJECT_NAME> --dry-run
```

그 정보를 바탕으로 아래와 같은 항목을 `$HOME/.ssh/config` 에 추가한다.

```
Host uk-00
    User kyungho_jeon_neubla_com
    HostName compute.2047194287923015544
    IdentityFile /Users/kyungho.jeon/.ssh/google_compute_engine
    CheckHostIP no
    ProxyCommand /opt/homebrew/bin/python3 -S /Users/kyungho.jeon/tools/google-cloud-sdk/lib/gcloud.py compute start-iap-tunnel neubla-uk-dev-eu-we2-cin %p --listen-on-stdin --project=neubla-uk-001 --zone=europe-west2-c --verbosity=warning
    ProxyUseFdpass no
    CheckHostIP no
    HashKnownHosts no
    HostKeyAlias compute.2047194287923015544
    IdentitiesOnly yes
    StrictHostKeyChecking no
    UserKnownHostsFile /Users/kyungho.jeon/.ssh/google_compute_known_hosts
```


Tunnel을 만든다.

```
ssh -L 8822:localhost:22 uk-00
```

## TODO

* (GCP IAP 가 아닐 경우) Teleport 와 연계해서 사용할 수 있을지?
* Network Bandwidth 문제는 없는지?
