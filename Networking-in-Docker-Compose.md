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
3. `db` 의 설정을 따르는 컨테이너가 생성됩니다. `myapp_default`라는 네트워크에 `db` 이라는 이름으로 합류합니다.

각 container는 `web` 과 `db` 라는 호스트네임을 찾을 수 있습니다. 예를 들면, `web` 의 어플리케이션 코드는 `postgres://db:5432` 라는 URL에 접속해서 Postgres 데이터베이스를 사용할 수 있습니다.

`HOST_PORT`와 `CONTAINER_PORT`의 차이를 명확히 하는 것이 중요합니다. 위의 예제에서, `db` 의 `HOST_PORT`는 `8001` 이고 `CONTAINER_PORT`는 `5432` 입니다. 서비스 사이의 통신은 `CONTAINER_PORT`를 사용합니다. `HOST_PORT`가 정의되어 있을 때, 서비스는 swarm 밖에서도 접근이 가능합니다. 

## Links

Links 는 또 다른 alias 를 정의할 수 있게 해 줍니다. 서비스 끼리 통신을 하는 데에 필수적이지는 않습니다. (위에서 설명한 대로) 각 서비스는 다른 서비스의 이름으로 접근할 수 있습니다. 다음 예제에서 `db`는 `web`으로부터 `db` 또는 `database`라는 호스트네임으로 접근할 수 있습니다.

```
version: "3.9"
services:

  web:
    build: .
    links:
      - "db:database"
  db:
    image: postgres
```