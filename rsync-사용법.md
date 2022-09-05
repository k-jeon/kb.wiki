https://www.lesstif.com/system-admin/rsync-data-backup-12943658.html

lesstif.com 에 워낙 잘 정리되어 있는 내용이지만, 매번 검색하기는 번거로우므로 사용할 때 마다 예제를 이 페이지에 추가하도록 한다.

```
rsync -avzh /home/gildong.hong/ <remote-ip-address>:/remote/home/gildong.hong
rsync -e 'ssh -p 3023' -avzh /home/kyungho.jeon/ leaders.myds.me:/raid/home/kyungho.jeon
```

Source 에 trailing slash (`/`) 가 있느냐 없느냐에 따라 behavior가 다르다. 위의 예에서 보듯, source에 trailing slash가 없었다면 `/raid/home/gildong.hong/gildong.hong` 이라는 directory가 생길 수 있다.

그리고 사실 요즘 ssh 를 기본 포트인 22번 포트를 사용하는 경우는 거의 없다. 포트를 바꾸려면:

```
rsync -e 'ssh -p 3023' -avzh /home/gildong.hong/ <remote-ip-address>:/remote/home/gildong.hong 
```

와 같이 `-e` 옵션을 추가한다.