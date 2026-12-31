# 모니터링과 상태 확인

클러스터가 지금 얼마나 바쁜지, 내 잡이 GPU를 잘 쓰는지 확인하는 방법입니다.

노드, GPU 타입, 파티션, QoS 같은 클러스터 구성은 늘 현재 값을 보여 주는 `sq`, `qos`, `sinfo`로 확인하세요.

## 자원 현황 한눈에 보기: `sq`

`sq`는 모든 노드에 있는 클러스터 현황 명령입니다. 큐를 상태별 색으로 보여 주고, 사용자별 점유, 팀별 몫,
GPU 타입별, 노드별 CPU, 메모리, GPU 사용량을 표로 출력합니다.
표는 잡이 실제로 요청할 수 있는 자원만 세므로, 표의 숫자가 곧 지금 요청할 수 있는 양입니다.

```bash
sq          # 전체 잡 + 사용자별 점유(Users) + 팀별 몫(Teams) + 자원 표(Resources)
sq --help   # 전체 옵션 (항상 최신)
```

- 자원 표의 각 칸은 `사용/전체`입니다.
- 노드 상태(`STATE`)는 다섯 가지입니다. `idle`(비어 있음), `mix`(일부 사용), `alloc`(꽉 참),
  `drain`(관리자가 새 잡을 막음), `down`(쓸 수 없음, 응답하지 않는 노드도 포함).
  새 잡을 받지 못하는 노드는 빨간색으로 보입니다.
- Slurm이 주는 전체 상태(`mixed+drain`, `idle+not_responding` 등)는 `sq --detail`로 봅니다.
- 잡 목록은 대기 중인 잡, 실행 중인 잡 순서로 나오고, 각각 파티션, 노드, QoS, 아이디, 잡 번호 순서로 정렬됩니다.
  대기 중인 잡은 아직 노드가 없어 파티션 다음에 바로 QoS 순서입니다. 우선순위가 높은 잡부터 보려면 `sq --sort=-prio`를 씁니다.
- 대기 중인 잡에는 Slurm의 대기 사유 코드(`(Priority)`, `(Resources)` 등)가 그대로 나오고, 비슷한 사유끼리 같은 색으로 묶입니다.
  사유별 대처는 [문제 해결](troubleshooting.md#잡이-안-돌-때-pending)에 있습니다.

사용자 표(Users)는 사람마다 팀(`TEAM`), 실행 중인 잡 수(`RUN`), 대기 중인 잡 수(`PEND`, 배열 잡은 대기 중인 태스크마다 하나로 셉니다),
쓰고 있는 노드, CPU, 메모리, GPU와 전체 GPU 중 차지하는 비율(`SHARE`)을 보여 줍니다. GPU는 타입마다 두 칸으로 나뉩니다. `HIGH`는 `high`(팀 몫)로 쓰는 GPU 수이고,
`LOW`는 `low`(선점될 수 있음)로 쓰는 GPU 수입니다. 팀은 `TEAM` 칸의 색과 이름으로 구분하고, 같은 팀은 모든 표에서 같은 색입니다.

그 아래 팀 표(Teams)는 팀마다 한 줄로, `high`로 지금 쓰고 있는 팀 몫을 GPU 타입별로(사용/한도와 막대) 보여 줍니다. 팀 몫은 팀원 모두가 함께 씁니다. 몫이 다 찼다면 사용자 표에서
같은 팀이면서 `HIGH` GPU를 쓰는 분을 찾아 GPU를 비워 주실 수 있는지 여쭤 보세요.

## 내가 쓸 수 있는 몫: `qos`

`sq`가 클러스터에 남은 자원을 보여 준다면, `qos`는 **그중 내가 쓸 수 있는 몫**을 보여 줍니다.
클러스터가 한가해 보이는데 내 잡이 `(AssocGrpLicense)` 같은 사유로 대기 중이라면 `qos`를 보세요.

```bash
qos         # QoS마다 사용량과 한도, 최대 시간, 선점 관계
qos --help  # 전체 옵션 (항상 최신)
```

- 각 칸은 `사용/한도`입니다. 한도가 없으면 `9/-`처럼 한도 자리가 `-`입니다.
- `CPU` 칸은 **내** CPU 잡이 쓰는 CPU 수와 한 사람의 한도입니다. CPU 잡 줄에 나옵니다.
- GPU 타입 칸은 **내** GPU 잡이 쓰는 GPU 수입니다. GPU 잡 줄에 나옵니다. 팀 몫이 있는 `high`에서만 **내 팀 전체**가 쓰는 GPU 수와 팀 몫을 보여 줍니다.
- 여러 팀이 함께하는 프로젝트의 QoS는 그 프로젝트 전체가 쓰는 GPU 수와 한도를 보여 줍니다.
- 아래 팀 표(Teams)는 `sq`의 팀 표와 같습니다.

QoS가 무엇인지는 [Slurm 레퍼런스](../reference/slurm.md#qos)에 있습니다.

!!! tip "자세한 옵션"
    자세한 옵션과 표 읽는 법은 `sq --help`, `qos --help`에 있습니다. 도움말은 명령이 직접 만들어 늘 최신입니다.
    옵션 목록은 [Slurm 레퍼런스](../reference/slurm.md#클러스터-명령의-옵션)에도 있습니다.

## Slurm 기본 명령

### 노드와 자원

```bash
sinfo                               # 파티션별 요약
sinfo -N -l                         # 노드별 상세 (CPU, 메모리, 상태)
sinfo -o "%G"                       # GPU 타입 확인
scontrol show node <노드 이름>       # 특정 노드의 할당, 여유 자원
```

### 큐

```bash
squeue                  # 전체
squeue --me             # 내 잡
squeue --me --start     # 대기 중인 잡의 예상 시작 시각 (추정)
```

### 우선순위

```bash
sprio -l                # 대기 중인 잡의 우선순위 구성
sprio -j <JOBID> -l     # 특정 잡의 우선순위 구성
```

우선순위를 정하는 방식은 [Slurm 레퍼런스](../reference/slurm.md#우선순위)에 있습니다.

### 끝난 잡 분석

```bash
sacct -j <JOBID> --format=JobID,JobName,State,Elapsed,AllocTRES%40,MaxRSS,ExitCode
sacct -S today -X --format=JobID,JobName,State,Elapsed
```

- `MaxRSS`로 실제 메모리 사용량을 보고 다음 잡의 요청량을 조정하세요.
- `State`, `ExitCode`로 실패 원인을 찾습니다. -> [문제 해결](troubleshooting.md)

## 내 잡이 실행 중인 노드 { #내-잡이-도는-노드 }

- `sq`: 내 잡의 **NODE(REASON)** 열에 나옵니다. 실행 중인 잡은 그 노드가, 대기 중인 잡은 대기 사유가 보입니다.
- `scontrol show job <JOBID>`: `NodeList`에 노드가, `AllocTRES`에 받은 GPU 수가 나옵니다.
- `usage gpu <JOBID>`: 잡이 실행된 노드와 GPU 수, 그 GPU의 사용률, 메모리, 전력을 보여 줍니다.
- [웹 대시보드](#웹-대시보드)에서는 잡이 실행 중인 노드와 GPU를 찾아 그 노드의 상태를 볼 수 있습니다.

## 내 잡의 GPU 사용 확인

노드에 들어가지 않고 보려면 `usage gpu <JOBID>`를 씁니다. 실시간으로 보려면 잡이 실행 중인 노드에 들어가세요.

```bash
srun --jobid=<JOBID> --overlap --pty bash -i

# 그 안에서
nvidia-smi              # GPU 사용률, 메모리 (반복: watch -n1 nvidia-smi)
nvidia-smi dmon         # 시간축 GPU 모니터
htop                    # CPU, 메모리
```

- **GPU 사용률이 낮게 머물면** 데이터 로딩 병목일 수 있습니다. 데이터로더 워커 수를 늘리고,
  데이터를 `/scratch`에 두고, 묶음 포맷을 쓰세요. -> [스토리지](storage.md)
- **GPU 메모리가 거의 차지 않으면** 배치 크기를 키워 보세요.

## 웹 대시보드

클러스터와 내 잡의 상태를 브라우저에서 언제든 볼 수 있습니다. 잡을 내기 전에 클러스터가 얼마나 바쁜지 보거나,
내 잡이 실행 중인 노드의 GPU, CPU, 메모리를 확인할 때 쓰세요.

<!-- BEGIN GENERATED: service:dashboard -->대시보드(Grafana)는 브라우저에서 클러스터 계정(아이디와 비밀번호) 또는 Slack 계정으로 로그인해 볼 수 있습니다. 대시보드 주소는 로그인 노드에 접속하면 나오는 배너의 `dashboard` 줄에 있습니다.<!-- END GENERATED: service:dashboard -->

<!-- BEGIN GENERATED: service:dashboards -->
- **Cluster > Cluster overview**: 클러스터 전체를 한 화면에: 호스트, 열린 알림, GPU 할당률과 사용률, 잡, 디스크 사용률.
- **Nodes > GPU node**: GPU 노드 한 대의 GPU(사용률, 메모리, 온도, 전력), CPU, 메모리, 디스크, 네트워크. 노드는 위쪽의 **hostname**에서 선택합니다.
- **Nodes > Node details**: 모든 호스트의 자세한 수치(CPU, 메모리, 디스크, 네트워크). 호스트는 위쪽의 **nodename**에서 선택합니다.
- **Slurm > Slurm scheduler**: 클러스터 전체의 노드 상태, 사용 중인 CPU와 GPU, 실행 중인 잡과 대기 중인 잡.
- **Slurm > GPU allocation**: GPU별 현재 사용자와 잡(**Allocations now**), 잡별 GPU 사용률과 메모리, 사용자별, 팀별 할당. 내 잡이 실행 중인 노드와 GPU도 여기서 확인할 수 있습니다.
- **Storage > NFS and disks**: 공유 스토리지(NFS)의 노드별 읽기와 쓰기. 노드, 사용자, 잡이 각각 차지한 디스크 시간(**Top jobs by disk time (estimated)**).
- **Storage > Storage by person**: 사용자 한 명의 파일시스템별 사용량과 파일 수(경고 수준과 한도), 정리 후보 폴더, 잡과 로그인의 I/O 추이. 값은 `usage storage`와 같습니다. 사용자는 위쪽의 **user**에서 선택합니다.
<!-- END GENERATED: service:dashboards -->

## Slack 알림

- **GPU 사용 현황**: <!-- BEGIN GENERATED: reports:usage -->매시간<!-- END GENERATED: reports:usage --> 갱신되는 클러스터의 GPU 사용 현황이 Slack <!-- BEGIN GENERATED: chat:status -->`#infra-status-dsail`<!-- END GENERATED: chat:status -->에 올라옵니다.
- **<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job --> 알림**: <!-- BEGIN GENERATED: rule:gpu-idle -->할당받은 GPU 중 **한 장이라도** 쓰지 않은 채 **2시간**이 지나면 잡을 **자동으로 취소**한 뒤 알려 드립니다. 냉각 불량 등 이상이 감지된 GPU는 제외합니다.<!-- END GENERATED: rule:gpu-idle -->
  알림을 받으셨다면 다시 제출하기 전에 코드가 GPU를 쓰는지 확인해 주세요.
  -> [디버깅 규정](../policy/rules.md#디버깅)
- **잡 알림**: <!-- BEGIN GENERATED: service:job_notices -->잡에 `--mail-type=END,FAIL`(또는 `BEGIN`, `ALL` 등)을 지정하면 잡이 그 상태가 될 때 잡의 소유자에게 DM으로 알려 드립니다. `--mail-user`는 지정하지 않아도 됩니다. 짧은 시간에 알림이 여러 번 생기면 한 메시지로 묶어 보냅니다. 알림은 봇의 홈 탭에서 끌 수 있습니다.<!-- END GENERATED: service:job_notices -->

## 더 읽기

- 잡이 실행되지 않으면 -> [자주 묻는 질문과 문제 해결](troubleshooting.md)
- Slurm 개념 -> [Slurm 기초](../start/slurm-basics.md)
