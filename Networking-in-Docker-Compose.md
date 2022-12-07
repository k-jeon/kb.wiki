Compose file format version 2 혹은 기 이상을 기준으로 하는 내용.

기본적으로 Compose 는 single network 을 셋업합니다. 한 서비스에서 각 컨테이너는 default network에 join 합니다. 따라서 같은 network에 있는 container끼리는 *reachable* and *discoverable* 합니다.

예를 들어서 당신의 어플리케이션이 `myapp` 이라는 디렉토리에 있고, `docker-compose.yml` 파일이 다음과 같다고 해 봅시다.

```
version: "3.9"
services:
  web:
    build: .
    ports:
      - "8000:8000"
  db:
    image: postgres
    ports:
      - "8001:5432"
```

`docker compose up` 을 하면 다음과 같은 일들이 일어납니다.

1. `myapp_default` 라는 network가 생성됩니다
2. `web` 의 설정을 따르는 컨테이너가 생성됩니다. `myapp_default`라는 네트워크에 `web` 이라는 이름으로 합류합니다.
3. 