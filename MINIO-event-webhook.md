MINIO 는 AWS 의 S3 와 마찬가지로 bucket에서 발생하는 각종 이벤트를 webhook 으로 전달할 수 있다.

Minio는 시작되어 있고, `myminio` 라는 이름으로 ALIAS 가 설정되어 있다고 가정하자. 다음과 같이 event notification endpoint 를 설정한다.

```
mc admin config set myminio notify_webhook:PRIMARY endpoint=http://192.168.0.142:8181/
mc admin service restart myminio
```

`192.168.0.142:8181` 에 있는 endpoint를 `PRIMARY` 라는 이름의 target으로 등록하라는 뜻이다.

`sample-videos` 라는 bucket에 새로운 object 가 생성되는 이벤트에 대한 notification을 받고 싶다고 하자. 

```
mc event add myminio/sample-videos arn:minio:sqs::primary:webhook --event put --suffix .json
```

`--suffix` 는 object의 이름이 특정 문자열로 끝나는 경우에만 이벤트를 발생시킨다. 반드시 필요한 옵션은 아니다.

잘 등록되었는지 확인하자:

```
mc event list myminio/sample-videos
```

아래와 같은 출력이 나올 것이다:

```
arn:minio:sqs::PRIMARY:webhook   s3:ObjectCreated:*   Filter: suffix=".json"
```



