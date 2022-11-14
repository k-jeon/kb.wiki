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

## TODO

* Teleport 와 연계해서 사용할 수 있을지?

