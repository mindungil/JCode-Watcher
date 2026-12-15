# Watcher PostgreSQL 배포

Watcher의 이벤트는 PostgreSQL에만 저장합니다. 옛 SQLite 기록은 PostgreSQL로 옮겼고 SQLite 볼륨은 2026-12-15에 퇴역했습니다(아래 "SQLite 퇴역").

## 배포 순서

1. `watcher-postgres-app` Secret의 `uri`에 CNPG가 제공하는 `postgresql://` 연결 문자열을 설정합니다. Backend와 Alembic이 이를 psycopg 드라이버 URL로 정규화합니다.
2. 각 환경 Namespace에 32자 이상의 서로 다른 무작위 토큰을 만듭니다. 수집용은 `watcher-collector-auth`, JCode Backend 조회용은 `watcher-query-auth` Secret의 `token` 키에 저장합니다. 수집기는 조회 토큰을 받지 않고 Watcher Backend는 두 토큰을 모두 받습니다.
3. 확인된 commit 이미지 digest를 `deploy/set-image-digests.py`로 dev overlay에 기록합니다.
4. `deploy/deploy.sh dev`를 실행합니다. 이 스크립트는 Backend를 내리고 `alembic upgrade head` Job을 완료한 뒤 Backend와 수집기를 올립니다.
5. Snapshot, Build, Run 등록·조회와 `/ready`, Pod 재시작 후 데이터 유지를 확인합니다.
6. 같은 digest를 production overlay에 기록하고 `deploy/deploy.sh production`을 실행합니다.

Backend와 migration Job에는 SQLite PVC를 마운트하지 않습니다. PostgreSQL 연결 실패 시 `/ready`만 실패하며 `/health`는 프로세스 상태를 계속 반환합니다.

최초 production 전환에서는 기존 수집기를 먼저 중단하고 SQLite 백업을 완료한 뒤 배포합니다. 새 Backend가 준비되기 전에 구형 수집기를 다시 시작하지 않습니다.

Filemon과 Procmon은 강의 Namespace의 `jcode.io/course-id` annotation을 읽어 `course_id`를 결정합니다. 이 권한은 `watcher-course-metadata-reader` ClusterRole의 Namespace `get`으로 제한됩니다.

수집 이벤트는 전송 전에 노드별 hostPath의 `event-spool.db`에 기록됩니다. Backend 장애나 수집기 재시작 후에도 같은 `event_id`로 배치 재전송되며, Backend는 배치를 한 트랜잭션으로 저장합니다. 해당 노드가 유실되면 미전송 이벤트도 함께 유실될 수 있으므로 노드 폐기 전 spool 잔여량을 확인합니다.

Production Filemon snapshot 볼륨은 Longhorn `watcher-filemon-pvc`를 사용합니다. dev overlay는 같은 PVC 선언의 StorageClass와 크기만 `nfs-dev`, 5Gi로 변경합니다.

Production Filemon은 공유 NFS에서 원격 Pod의 쓰기가 inotify로 전달되지 않는 제약을 피하기 위해 단일 Deployment로 실행합니다. 전체 NFS를 순회하지 않고 V2 불변 경로인 `사용자 작업공간/assignment-<id>` 아래의 지원 소스 파일만 5초 간격으로 열어 NFS 속성 캐시를 갱신한 뒤 비교합니다. 최초 스캔은 기준 상태만 만들며 이후 생성·수정·삭제부터 수집합니다.

Generator가 수행하는 스타터 배포·과제 이관·복원·보관·회원 탈퇴는 Workspace 루트의 `.jcode-system-mutations` marker로 구분합니다. Filemon은 진행 중 marker와 완료 직후 30초 이내의 파일 삭제를 시스템 기준선 변경으로 처리하며 학생 활동으로 저장하지 않습니다.

`deploy/deploy.sh`는 과거 Filemon DaemonSet을 제거한 뒤 단일 Deployment를 적용합니다. 여러 Filemon 인스턴스를 동시에 실행하면 같은 NFS 이벤트를 중복 저장할 수 있으므로 replica 수는 1이고 교체 방식은 `Recreate`입니다.

Filemon의 `/ready`는 감시 스레드와 이벤트 재전송 루프가 시작된 뒤에만 200을 반환합니다. `/metrics`는 liveness와 메트릭 수집용이며 readiness 기준으로 사용하지 않습니다.

Filemon과 Procmon 로그 및 spool은 노드별 hostPath에 분리합니다. 로그는 파일당 10MiB, 백업 5개로 순환하며 기존 로그 PVC를 다시 마운트하지 않습니다. 기존 로그 PVC(`watcher-filemon-logs-pvc`, `watcher-procmon-logs-pvc`)는 2026-12-15에 삭제했습니다.

## SQLite 퇴역 (2026-12-15)

- 강의·과제에 대응되는 옛 SQLite 이벤트는 2026-09-29에 `public.build_event`, `public.run_event`, `public.snapshot_event`로 가져왔습니다. 2026-12-15에 class·과제 묶음별 건수와 내용 해시가 모두 일치함을 확인했습니다.
- 과제에 대응되지 않아 위 테이블에 넣을 수 없는 실제 강의 이벤트(과제 폴더 밖 실행 `hw_name=unknown`, `hwN`이 아닌 폴더의 스냅샷)는 `legacy.sqlite_run_event`(11,058행)와 `legacy.sqlite_snapshot_event`(480행)에 원본 값 그대로 보관합니다. Backend와 대시보드는 `legacy` 스키마를 읽지 않습니다.
- 테스트 강의(`test-1`, `jct-1`, `test252-2`, `test2502`) 기록은 옮기지 않았습니다.
- `watcher-backend-pvc`(SQLite) 볼륨과 그 백업은 삭제했습니다. PostgreSQL이 Watcher 기록의 유일한 원본이며 CNPG 백업으로 보호됩니다.
