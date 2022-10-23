## Slurm 이란?

## 설치

[Quickstart Guide](https://slurm.schedmd.com/quickstart_admin.html) 를 따른다. Slurm 을 설치하기 전 [MUNGE](https://github.com/dun/munge)를 설치해야 한다.

### MUNGE 설치

MUNGE는 일종의 인증 서비스이다.

> is an authentication service for creating and validating user credentials. It is designed to be highly scalable for use in an HPC cluster environment. It provides a portable API for encoding the user's identity into a tamper-proof credential that can be obtained by an untrusted client and forwarded by untrusted intermediaries within a security realm. Clients within this realm can create and validate credentials without the use of root privileges, reserved ports, or platform-specific methods.

구체적인 설치 과정은 다음과 같이 [MUNGE Installation Guide](https://github.com/dun/munge/wiki/Installation-Guide) 를 따른다.

1. 준비
    * `munge` 라는 시스템 어카운트를 만든다. 로그인이 되지 않게 하기 위해 기본 shell을 `/usr/sbin/nologin` 으로 한다.
    * 클러스터에 포함된 노드들의 사용자 어카운트를 만들 때, 노드간 UID와 GID가 일치해야 한다.
    * 노드들의 시스템 clock을 동기화한다. 보통 5분 이내로만 동기화되면 된다. (아마도 head node에 NTP 서버를 설치하고, 클러스터에 있는 다른 노드들이 head node와 동기화 하는 것이 좋을 것 같다.)

2. 의존성 소프트웨어 설치
    * [Libgcrypt](https://www.gnupg.org/software/libgcrypt/index.html) 또는 [OpenSSL](https://www.openssl.org/)
        * Libgcrypt 의 경우 Ubuntu에서는 `libgcrypt20-dev` 패키지를 설치하면 된다
    * [bzip2](http://www.bzip.org/), [zlib](http://www.zlib.net/)
    * [pkgconf](http://pkgconf.org/) or [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/)
3. [Releases](https://github.com/dun/munge/releases) 에 가서 최신 release를 다운로드한다.
4. 빌드
```
  $ tar xJf munge-0.5.15.tar.xz
  $ cd munge-0.5.15
  $ ./configure \
     --prefix=/usr \
     --sysconfdir=/etc \
     --localstatedir=/var \
     --runstatedir=/run
  $ make
  $ make check
  $ sudo make install
```
위 명령으로 빌드하면 다음과 같은 디렉토리를 만들어 주어야 한다.

* `/etc/munge`
* `/var/lib/munge`
* `/run/munge`

또한 ownership과 permission을 적절히 설정해 주어야 한다. [Securing the installation](https://github.com/dun/munge/wiki/Installation-Guide#securing-the-installation)을 참조한다.

5. 설정
    1. key 를 생성한다: `sudo -u munge /sbin/mungekey --verbose`
    2. `/etc/munge/munge.key` 에 key가 잘 생성되었나 확인한다
    3. `/etc/default/munge` 를 열어서 `OPTIONS` 가 있는 line을 comment out 한다. 
6. 실행

```
sudo systemctl start munge
systemctl status munge
```

만약 정상적으로 시작되지 않는다면, `/var/log/munge/munged.log` 를 확인해 보자. 

### Slurm 설치

* `munge` 처럼 `slurm` 이라는 사용자를 시스템 계정으로 만든다.
* [Downloads](https://www.schedmd.com/downloads.php) 페이지에서 최신 stable 버전을 다운로드한다. 
* `tar --bzip -x -f slurm*tar.bz2`
* `cd slurm-22.05.5/`
* `./configure`
* `make` and `sudo make install`
* `./configure` 에서 `--prefix` 옵션을 주지 않았다면 `/usr/local/bin` 에 설치된다.

#### Slurm Configuration Tool

버전 22.05 부터는 [Slurm Configuration Tool](https://slurm.schedmd.com/configurator.html)을 이용해서 복잡한 설정파일을 자동으로 생성할 수 있다.

