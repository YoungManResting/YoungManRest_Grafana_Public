# 쉬었음닷컴 · 모니터링

쉬었음닷컴의 웹, 실시간 협업 서버, 백엔드, 데이터베이스, 캐시 상태를 확인하는 Grafana 대시보드 모음입니다. Docker Compose로 Grafana와 Prometheus를 로컬에서 실행하면 대시보드 5개가 자동으로 등록됩니다.

| 대시보드 | 데이터 소스 | 주요 지표 | 패널 |
| --- | --- | --- | ---: |
| YoungManRest_FE | CloudWatch · ECS | CPU, 메모리, 실행 중인 태스크 | 3 |
| YoungManRest_WS | CloudWatch · ECS | CPU, 메모리, 실행 중인 태스크 | 3 |
| YoungManRest_BE | Prometheus · Spring Boot | 요청량, 오류율, 응답 시간, JVM, 연결 풀 | 6 |
| YoungManRest_DB | CloudWatch · RDS | 연결 수, 스토리지, IOPS, 네트워크 | 6 |
| YoungManRest_Redis | CloudWatch · ElastiCache | 엔진 CPU, 메모리, 연결 수, 캐시 적중률 | 6 |

## 로컬 실행

Docker Compose가 설치된 환경에서 처음 실행할 때 다음 명령으로 환경 파일을 만듭니다.

```sh
cp -n .env.example .env
openssl rand -hex 24
```

생성한 값을 `.env`의 `GRAFANA_ADMIN_PASSWORD`에 입력한 뒤 실행합니다.

```sh
docker compose up -d
docker compose ps
```

[Grafana](http://localhost:3000)에 `admin`과 지정한 비밀번호로 로그인하고 **Dashboards**를 엽니다. 포트가 사용 중이면 `.env`에서 포트를 변경하세요. 처음 생성한 관리자 비밀번호는 Grafana 볼륨에 보존됩니다.

## 메트릭 연결

대시보드에는 실제 운영 데이터나 인증 정보가 포함되지 않습니다. 데이터 소스를 연결하기 전에는 패널에 **No data** 또는 인증 오류가 표시될 수 있습니다.

### Spring Boot

[Prometheus 설정](prometheus/prometheus.yml)은 호스트의 9091 포트에서 `/actuator/prometheus`를 15초마다 수집합니다. 백엔드 주소가 다르면 `targets`를 수정하고 `docker compose restart prometheus`를 실행하세요. 대시보드 쿼리가 참조하는 `job_name`은 `youngman-rest-be`로 유지합니다. [수집 상태](http://localhost:9090/targets)에서 연결을 확인할 수 있습니다.

### CloudWatch

Grafana의 기본 AWS 인증 체인을 사용합니다. 로컬 구성에는 AWS 자격 증명이 전달되지 않습니다. 사용 환경에 맞게 읽기 권한을 갖춘 인증 수단을 구성하고, 대시보드 상단의 예시 값을 본인 리소스 이름으로 바꾸세요.

- 웹과 실시간 협업 서버에는 ECS 클러스터 이름과 서비스 이름을 입력합니다.
- PostgreSQL에는 DB 인스턴스 식별자를, Redis에는 캐시 클러스터 ID를 입력합니다.
- 기본 리전은 `ap-northeast-2`입니다. 다른 리전을 사용한다면 데이터 소스와 패널의 리전을 함께 변경하세요.

## 종료

`docker compose down`으로 컨테이너를 종료합니다. 이름 있는 볼륨의 데이터는 유지됩니다.
