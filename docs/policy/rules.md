# 클러스터 사용 규정

여러 사람이 클러스터를 함께 편하게 쓰기 위한 약속입니다. 모든 사용자와 AI 에이전트에게 똑같이 적용됩니다.
지금 적용되는 규정은 모두 이 페이지에 있고, 바뀌는 내용과 날짜는 공지로 알려 드립니다.

!!! info "처음이라면 한 번 읽어 주세요"
    잡 하나가 다른 사람의 연구 일정에 영향을 줄 수 있어, 서로 불편이 없도록 기준을 정리했습니다.
    아래 핵심 요약부터 읽어 보시고, 궁금한 점은 편하게 문의해 주세요. -> [도움 받기](../help.md)

## 핵심 요약

1. **GPU를 점유하는 세션**(인터랙티브 셸, 노트북, 대기 중인 추론 서버 등)은 **팀 QoS**로 실행하고, 다 쓰면 **즉시 반납**하세요.
2. **SSH 키를 반드시 등록**하세요. 비밀번호를 여러 번 틀리면 접속 IP가 차단됩니다.
3. **AI 에이전트(Claude Code, Codex CLI 등)는 쓸 수 있지만, 그 에이전트에 [AI 에이전트 규칙](ai-agents.md)을 반드시 넣어야 합니다.** 에이전트가 한 일의 책임은 그 에이전트를 실행한 사용자에게 있습니다.

## 잡 제출 규칙

모든 잡은 아래 규칙을 지켜야 합니다.

--8<-- "job-rules.md"

### <!-- BEGIN GENERATED: rule:running-limits:title -->실행 자원 한도<!-- END GENERATED: rule:running-limits:title --> { #running }

<!-- BEGIN GENERATED: rule:running-limits -->
한 사람이 동시에 실행하는 잡 수와 자원에는 QoS마다 한도가 있습니다. 한도는 `qos`로 확인하세요. 한도에 도달하면 다음 잡은 실행 중인 잡이 끝날 때까지 **대기**합니다.
<!-- END GENERATED: rule:running-limits -->

QoS별 한도는 [QoS](../reference/slurm.md#qos) 표에 있습니다. 내가 쓰고 있는 자원은 <!-- BEGIN GENERATED: rule:running-limits:check -->`usage submit`<!-- END GENERATED: rule:running-limits:check -->으로 확인합니다.

### 제출 잡 한도 { #submit }

<!-- BEGIN GENERATED: rule:queued-jobs -->
대기 중인 잡과 실행 중인 잡을 합쳐 한 사람이 **500개**까지 제출할 수 있습니다. 배열 잡은 태스크 수만큼 셉니다.
<!-- END GENERATED: rule:queued-jobs -->
앞의 잡이 끝나거나 필요 없는 잡을 취소하면 다시 제출할 수 있습니다. 내 잡 수와 남은 수는 <!-- BEGIN GENERATED: rule:queued-jobs:check -->`usage submit`<!-- END GENERATED: rule:queued-jobs:check -->으로 봅니다.

### 노드당 GPU 수 { #gpu-per-node }

잡 하나가 한 노드에서 쓰는 GPU 수는 <!-- BEGIN GENERATED: policy:gpus_per_node -->1, 2, 4, 8<!-- END GENERATED: policy:gpus_per_node --> 중 하나여야 합니다.

!!! tip "QoS와 내 팀 QoS 확인"
    `qos`를 실행하세요. 쓸 수 있는 QoS, 선점 관계(무엇을 선점하고 무엇에 선점당하는지), 팀 몫 사용량이 한 번에 나옵니다.
    배경 설명은 [Slurm 레퍼런스: QoS](../reference/slurm.md#qos)를 보세요.

### <!-- BEGIN GENERATED: rule:unrunnable-job:title -->실행 불가 잡<!-- END GENERATED: rule:unrunnable-job:title --> { #unrunnable-job }

<!-- BEGIN GENERATED: rule:unrunnable-job -->
Slurm이 요청을 받아들일 노드가 없다고 판정한 잡(대기 사유 `BadConstraints`)은 실행되지 않습니다. 클러스터 구성이 바뀌어 요청한 GPU 타입이나 노드가 없어지면 이렇게 됩니다. CPU 잡이 쓸 수 있는 CPU 수가 요청보다 적어졌을 때도 같습니다. 이런 잡은 **1시간** 뒤 자동으로 취소합니다. 제출한 뒤에 클러스터 설정이 바뀌어 실행할 수 없게 된 잡은 먼저 실행할 수 있는 다른 파티션으로 옮기고, 그런 파티션이 없으면 취소한 뒤 DM으로 알려 드립니다. 요청을 바꿔 다시 제출하세요.
<!-- END GENERATED: rule:unrunnable-job -->

## 디버깅

디버깅하다 보면 **GPU를 점유**해야 할 때가 있습니다.

--8<-- "gpu-session-rules.md"

### GPU 유휴 잡 { #gpu-idle }

--8<-- "gpu-idle.md"

내 잡의 GPU 사용률은 <!-- BEGIN GENERATED: rule:gpu-idle:check -->`usage gpu`<!-- END GENERATED: rule:gpu-idle:check -->로 확인합니다.

!!! note "인터랙티브 잡은 선점되면 취소됩니다"
    `srun --pty`, `salloc` 잡은 선점되면 취소되고 다시 실행되지 않습니다. 잃으면 곤란한 작업은 배치 잡으로 돌리세요.

!!! danger "위반 시"
    규칙을 지키지 않은 GPU 점유 잡은 **관리자가 판단해 강제 종료**할 수 있고, 위반이 쌓이면 **제재**합니다.
    GPU를 **연달아 오래 점유해 다른 사람이 차례를 얻지 못한다고 관리자가 판단하면** 같은 조치를 합니다.

### Slurm 잡 밖 GPU 프로세스 { #gpu-outside-job }

GPU를 쓰는 프로세스는 Slurm 잡 안에서만 실행하세요.

<!-- BEGIN GENERATED: rule:gpu-outside-job -->
Slurm 잡 밖에서 GPU를 쓰는 것은 **금지**입니다. 발견하는 즉시 프로세스를 자동으로 종료합니다. 이런 일이 생기면 본인과 관리자에게 알립니다.
<!-- END GENERATED: rule:gpu-outside-job -->

### <!-- BEGIN GENERATED: rule:process-outside-job:title -->컴퓨팅 노드의 Slurm 잡 밖 프로세스<!-- END GENERATED: rule:process-outside-job:title --> { #process-outside-job }

<!-- BEGIN GENERATED: rule:process-outside-job -->
컴퓨팅 노드에서는 모든 프로세스를 Slurm 잡 안에서만 실행하세요. 잡 밖에서 프로세스(컨테이너 포함)를 실행하는 것은 **금지**입니다. 발견하는 즉시 자동으로 종료합니다. 이런 일이 생기면 본인에게 DM으로 알립니다.
<!-- END GENERATED: rule:process-outside-job -->

### 실행 중인 잡의 노드에 들어가야 할 때

작업 현황을 보거나 디버깅하려고 잡이 실행 중인 노드에 들어가려면, 아래 명령으로 그 잡 안에 셸을 여세요.

```bash
srun --jobid=<JOBID> --overlap --pty bash -i
```

이 밖에 **시스템 감시를 우회**해 자원을 점유하거나 **할당받지 않은 자원을 비정상적으로 쓰면** 예외 없이 엄중히 조치합니다(**무관용 원칙**).

## 접속 보안

**모든 노드에 방화벽**이 켜져 있고, 밖에서 접속하는 로그인 노드는 **무차별 대입 공격을 늘 막습니다**.

- 일정 기간 안에 **비밀번호를 여러 번 틀리면 접속 IP가 차단**됩니다. 차단 기준은 공개하지 않습니다.
- 차단됐다면 <!-- BEGIN GENERATED: bot:unban -->`/dsail-cluster unban`으로 해제를 신청하세요.<!-- END GENERATED: bot:unban --> -> [도움 받기](../help.md)
- 클러스터 계정의 새 비밀번호는 **8자 이상**이어야 합니다.
- IP 차단과 별개로 계정도 잠깁니다. 접속한 곳이 여러 군데라도 한 계정의 비밀번호를 **연달아 10번** 틀리면 그 계정의 비밀번호 로그인이 **15분 동안 잠깁니다**. 잠긴 동안에는 맞는 비밀번호로도 로그인할 수 없고, 15분이 지나면 풀립니다. SSH 키 로그인은 잠기지 않습니다.
- **반드시 SSH 키를 등록**해 비밀번호 없이 접속하세요. -> [SSH 키 등록 방법](../start/connect.md)
- 접속 주소와 포트는 계정을 발급할 때 관리자가 알려 줍니다 (`<로그인 주소>`, `<SSH 포트>`).

### SSH 접속 빈도 { #ssh-rate }

명령 하나마다 SSH 접속을 새로 열면 로그인 노드의 모든 사용자가 느려집니다. 여러 명령은 한 접속에서 실행하고, 같은 서버에 자주 접속해야 하면 연결을 다시 쓰세요(`ControlMaster`). -> [접속하기](../start/connect.md)

<!-- BEGIN GENERATED: rule:ssh-rate -->
한 사람이 새 SSH 접속을 **10분에 100번** 넘게 열면 **10분 동안 새 접속이 차단**됩니다. 24시간 안에 다시 차단되면 차단 시간이 2배씩 늘어나 최대 24시간까지 길어집니다. 차단된 동안 계속 시도해도 늘어납니다. 이미 열어 둔 접속은 끊기지 않습니다.
<!-- END GENERATED: rule:ssh-rate -->
내 접속 수는 <!-- BEGIN GENERATED: rule:ssh-rate:check -->`usage`<!-- END GENERATED: rule:ssh-rate:check -->로 봅니다.

### 외부 새 접속 빈도 { #outbound-connections }

클러스터에서 밖의 서버로 새 접속을 짧은 시간에 여러 번 열지 마세요. 여러 명령은 한 접속에서 실행하고, 같은 서버에 자주 접속해야 하면 연결을 다시 쓰세요(SSH는 `ControlMaster`).

<!-- BEGIN GENERATED: rule:outbound-connections -->
한 사람이 클러스터에서 외부의 같은 주소로 새 접속을 **1분에 20번** 넘게 열면 초과한 접속은 거부하고 DM으로 알려 드립니다. SSH를 포함해 웹(HTTP, HTTPS)이 아닌 모든 접속에 적용됩니다. 외부의 TCP 25번 포트로는 접속할 수 없습니다.
<!-- END GENERATED: rule:outbound-connections -->

### 터널 프로그램 { #tunnel }

내 PC에서 클러스터의 서비스에 접속할 때는 클러스터 밖의 서비스로 통로를 여는 터널 프로그램 대신 SSH 포트 포워딩을 쓰세요. -> [잡 레시피](../guide/job-recipes.md)

<!-- BEGIN GENERATED: rule:tunnel -->
cloudflared, ngrok, VS Code Tunnel 같은 터널 프로그램은 **금지**입니다. 접속을 차단하고, 실행된 프로그램은 즉시 자동으로 종료합니다. 이런 일이 생기면 본인과 관리자에게 알립니다. Tailscale은 사용할 수 있습니다.
<!-- END GENERATED: rule:tunnel -->

### 외부 접속 { #exposed-port }

<!-- BEGIN GENERATED: policy:ports -->
클러스터에서 연 포트에는 외부에서 접속할 수 없습니다. 노트북이나 추론 서버에는 **SSH 포트 포워딩**으로 접속하세요. 혼자 쓰는 서버라면 `127.0.0.1`로 여세요. 다른 주소로 열면 클러스터의 다른 사용자도 접속할 수 있습니다.
<!-- END GENERATED: policy:ports -->

### BMC 네트워크 { #bmc }

사용자는 노드에서 BMC 네트워크에 접속할 수 없습니다.

## 로그인 노드 한도 { #login }

로그인 노드는 모두가 함께 쓰는 접속 지점이라 **사용자마다 자원 한도**가 있습니다. <!-- BEGIN GENERATED: login:limits -->로그인 노드에서는 한 사람이 CPU 16개, 메모리 32 GiB, 프로세스 4,096개까지 쓸 수 있습니다.<!-- END GENERATED: login:limits -->

- VS Code 접속, 코드 편집, 가벼운 작업에는 충분합니다.
- **무거운 연산은 반드시 Slurm으로 컴퓨팅 노드에 제출**하세요. -> [첫 잡 실행하기](../start/first-job.md)
- 원격 편집은 **VS Code Remote-SSH**를 쓰세요. VS Code Tunnel은 [터널 프로그램](#tunnel)이라 금지입니다.

<!-- BEGIN GENERATED: login:private_dirs -->
로그인 노드의 `/tmp`, `/var/tmp`는 사용자마다 따로 쓰므로 다른 사용자의 파일이 보이지 않습니다.
<!-- END GENERATED: login:private_dirs -->

### <!-- BEGIN GENERATED: rule:login-leftovers:title -->로그인 노드 잔여 프로세스<!-- END GENERATED: rule:login-leftovers:title --> { #login-leftovers }

<!-- BEGIN GENERATED: rule:login-leftovers -->
로그인 노드에 남아 있는 프로세스 중 쓰지 않는 것만 정리합니다. 아래 프로세스는 그대로 둡니다.

- 접속해서 쓰고 있는 tmux, screen 세션과 그 안의 모든 프로세스
- 잡을 기다리는 `srun`, `salloc`
- 로그인 중인 사용자의 에디터 서버
- 실행 중인 작업

| 정리 대상 | 기준 | 조치 |
|---|---|---|
| tmux, screen, 에디터 서버에 속하지 않은 프로세스 | 사용 없이 **24시간** 경과 | 자동 종료 |
| 에디터나 노트북 서버(VS Code, Cursor, JetBrains, Jupyter 등)와 그 하위 프로세스 | 사용 없이 **12시간** 경과 | 자동 종료 |
| tmux, screen 세션 | 사용 없이 **30일** 경과 | 자동 종료 |
| Ctrl-Z로 멈춘 프로세스(tmux, screen, 에디터 서버 제외) | 멈춘 뒤 **3일** 경과 | 자동 종료 |
| 부모 프로세스가 회수하지 않은 좀비 프로세스 | **1시간** 초과 | 부모 프로세스에 SIGCHLD 신호 전송 |
| 로그인 기간이 끝난 계정의 모든 프로세스 | - | 자동 종료 |

종료한 뒤 본인에게 DM으로 알립니다. 내 프로세스 중 정리 대상이 있는지는 `usage`로 확인하세요.
<!-- END GENERATED: rule:login-leftovers -->

### <!-- BEGIN GENERATED: rule:login-load:title -->로그인 노드 과부하 프로그램<!-- END GENERATED: rule:login-load:title --> { #login-load }

<!-- BEGIN GENERATED: rule:login-load -->
스케줄러와 파일 서버는 모든 사용자가 함께 씁니다. 로그인 노드에서 이 둘에 큰 부하를 주는 프로그램은 정리합니다.

| 대상 | 기준 | 조치 | 대신 사용할 명령 |
|---|---|---|---|
| Slurm 명령(`squeue`, `sinfo`, `sacct` 등)을 계속 실행하는 프로그램 | 같은 조회를 **2초**에 한 번보다 자주, **10분** 동안 계속 | 자동 종료 | `sq -i <초>` |
| 공유 스토리지에서 `du`, `ncdu`, `dust`처럼 폴더 크기를 재는 프로그램 (cron 같은 예약 작업 제외) | **1분** 이상 실행 | 자동 종료 | `usage storage` |

종료한 뒤 본인에게 DM으로 알립니다.
<!-- END GENERATED: rule:login-load -->

## 스토리지 한도 { #disk }

<!-- BEGIN GENERATED: quota:section -->
스토리지에는 사용자마다 아래와 같은 용량과 파일 수 한도가 있습니다. **2026-12-09(수) 10:00부터** 한도에 도달하면 그 공간에 더 쓸 수 없고 새 잡도 제출할 수 없습니다. 사용량을 한도 아래로 줄이면 바로 풀립니다.

| 공간 | 용량 한도 | 파일 수 한도 |
|---|---|---|
| 로그인 노드의 `/` | 50 GiB | 25만 개 |
| `/home` | 10 TiB | 5,000만 개 |
| `/scratch` | 5 TiB | 2,500만 개 |

- 파일 수 한도는 용량에 비례합니다(1 TiB당 약 500만 개). 작은 파일이 수천만 개 쌓이면 파일 서버가 느려져 모든 사용자가 불편을 겪습니다. 작은 파일은 묶음 포맷(tar, WebDataset, HDF5, Arrow 등)으로 합쳐 두세요.
- **`/home` 임시 증량**: 잠시 더 필요하면 Slack에서 `/dsail-cluster increase`로 신청하세요. 사유를 적으면 승인 없이 한도가 5 TiB 늘어납니다.
    - 동시에 5명까지 쓸 수 있습니다. 자리나 `/home`의 여유가 부족하면 대기했다가 자동으로 시작합니다. 최근 1년 동안 적게 쓴 사람이 먼저입니다.
    - 30일은 보장되고 최장 90일입니다. 그 사이에 대기자가 있거나 `/home` 사용률이 80% 이상이면 먼저 끝날 수 있습니다. 끝나기 3일 전에 DM으로 알려 드립니다.
    - 끝나면 원래 한도로 돌아갑니다. 파일은 지우지 않지만, 한도 아래로 줄일 때까지 더 쓸 수 없습니다. 같은 명령으로 먼저 반납할 수 있습니다.
<!-- END GENERATED: quota:section -->

내 사용량과 한도는 <!-- BEGIN GENERATED: rule:disk:check -->`usage storage`<!-- END GENERATED: rule:disk:check -->로 봅니다. -> [스토리지: 용량 한도와 정리](../guide/storage.md#용량-한도와-정리)

## `/scratch` 정리 { #scratch }

`/scratch`에서 <!-- BEGIN GENERATED: rule:scratch-purge -->사용률이 **80%**를 초과하면 **60일 동안 아무도 읽거나 쓰지 않은 파일**을 오래 쓰지 않은 것부터 DM으로 알려 드리고 **3일 뒤**에 정리합니다. 필요한 파일은 그 전에 다른 공간으로 옮기세요. 공동작업 폴더 안의 파일은 정리하지 않습니다.<!-- END GENERATED: rule:scratch-purge -->
정리될 내 파일과 날짜는 <!-- BEGIN GENERATED: rule:scratch-purge:check -->`usage storage`<!-- END GENERATED: rule:scratch-purge:check -->로 봅니다. -> [스토리지: `/scratch`](../guide/storage.md#scratch-빠른-작업-공간)

## 공유 스토리지 I/O 과다 점유 { #io }

공유 스토리지는 모두가 함께 씁니다. 한 사람이 I/O를 과다 점유하면 아래 기준에 따라 자동으로 취소하고 알려 드립니다.

<!-- BEGIN GENERATED: rule:io-heavy -->
**I/O 점유율**은 `/home` 디스크 사용 시간 중 내 잡과 로그인 노드 프로세스가 차지하는 비율입니다. 최근 15분 평균 점유율이 **30% 이상**이면서 `/home` 응답이 **0.1초**보다 느린 컴퓨팅 노드가 **3대 이상** 있으면 **과다 점유**로 봅니다.

최근 **3시간** 동안 과다 점유한 시간을 더해 **1시간**이 되면, 내 잡과 로그인 노드 프로세스 중 점유율이 높은 것부터 내 점유율이 30% 미만이 될 때까지 자동으로 취소하고 알려 드립니다. 로그인 셸과 `tmux`처럼 접속을 유지하는 프로세스는 취소하지 않습니다.
<!-- END GENERATED: rule:io-heavy -->

내 I/O는 <!-- BEGIN GENERATED: rule:io-heavy:check -->`usage io`<!-- END GENERATED: rule:io-heavy:check -->로 봅니다. I/O를 줄이는 방법은 [스토리지: 공유 스토리지를 느리게 만들지 않는 법](../guide/storage.md#공유-스토리지를-느리게-만들지-않는-법)에 있습니다.

## 계정 종료 { #leave }

계정에 종료일이 있으면 그다음 날부터 새 잡을 제출할 수 없습니다. 실행 중인 잡은 그대로 실행됩니다.
종료일의 <!-- BEGIN GENERATED: policy:leave_grace_days -->14<!-- END GENERATED: policy:leave_grace_days -->일 뒤부터는 로그인할 수 없으니, 그 전에 파일을 옮겨 주세요.
<!-- BEGIN GENERATED: bot:leave -->졸업 등으로 계정을 정리할 때는 `/dsail-cluster leave`로 신청하세요.<!-- END GENERATED: bot:leave -->

## 컨테이너

컨테이너 사용법은 [컨테이너 가이드](../guide/containers.md)를 보세요.

### <!-- BEGIN GENERATED: rule:container-outside-slurm:title -->컴퓨팅 노드의 Slurm 잡 밖 컨테이너<!-- END GENERATED: rule:container-outside-slurm:title --> { #containers }

<!-- BEGIN GENERATED: rule:container-outside-slurm -->
컨테이너는 Slurm 잡 안에서만 실행하세요. 잡 밖에서 컨테이너를 실행하는 것은 **금지**입니다. 발견하는 즉시 자동으로 삭제하며, 볼륨은 그대로 둡니다. 이런 일이 생기면 본인과 관리자에게 알립니다.
<!-- END GENERATED: rule:container-outside-slurm -->

### 로그인 노드의 컨테이너 { #containers-login }

로그인 노드에서는 Enroot로 이미지를 받고 시험할 수 있습니다. 이미지 빌드는 CPU 잡에서 Podman으로 하세요. -> [컨테이너: Podman으로 이미지 빌드](../guide/containers.md#podman-build)

### <!-- BEGIN GENERATED: rule:container-cache:title -->컨테이너 이미지 정리<!-- END GENERATED: rule:container-cache:title --> { #container-cache }

자주 쓰는 이미지는 `.sqsh`나 `.sif` 파일로 `/home`에 저장해 두세요.

<!-- BEGIN GENERATED: rule:container-cache -->
각 노드에 받아 둔 컨테이너 이미지(Enroot, Podman)는 **7일** 동안 쓰지 않으면 자동으로 삭제합니다. 디스크 사용률이 **80%**를 넘으면 오래 쓰지 않은 것부터 삭제합니다. 사용 중인 이미지는 삭제하지 않습니다.
<!-- END GENERATED: rule:container-cache -->

삭제된 이미지는 다시 내려받을 수 있습니다. -> [컨테이너 가이드](../guide/containers.md)

## 대시보드

노드와 GPU 상태 확인은 [모니터링 가이드](../guide/monitoring.md)를 보세요.

## AI 사용 규정

AI 코딩 에이전트(Claude Code, Codex CLI 등)는 쓸 수 있습니다. 다만 에이전트는 사람보다 훨씬 빠르게, 지치지 않고 명령을 반복합니다.
실제로 AI 도구가 SSH 접속을 끝없이 재시도하다가 **기관 네트워크에서 클러스터 전체의 IP가 차단된** 사고가 있었습니다.
또 에이전트가 잡을 마구 내면 빈 GPU가 여러 노드에 조금씩 흩어져, 큰 잡이 들어갈 노드가 없어집니다(**GPU 자원 파편화**).

그래서 사용하는 모든 에이전트에 **[AI 에이전트 규칙](ai-agents.md)을 반드시 넣어야** 합니다. 넣는 방법은 그 페이지 첫머리에 있습니다.
에이전트가 규칙을 어겨도 **책임은 그 에이전트를 실행한 사용자**에게 있습니다.

## 위반 시 조치

| 행위 | 결과 |
|---|---|
| 규칙을 지키지 않은 GPU 점유 잡 | 관리자 판단으로 강제 종료, 누적 시 제재 |
| GPU를 연달아 오래 점유해 다른 사람의 차례를 막음 | 위와 같음 |
| 시스템 감시 우회, 비정상 자원 점유 | 무관용 원칙, 엄중 조치 |
| 비밀번호 반복 오류 | 접속 IP 차단 |
| AI 에이전트 규칙 위반 (재시도 루프, 무분별한 제출 등) | 그 잡 종료, 클러스터 이용 제한 가능 |

## 제출 전 체크리스트

- [ ] GPU 타입을 명시했나요? (`--gres=gpu:<GPU 타입>:N`)
- [ ] 노드당 GPU 수가 <!-- BEGIN GENERATED: policy:gpus_per_node -->1, 2, 4, 8<!-- END GENERATED: policy:gpus_per_node --> 중 하나인가요?
- [ ] GPU를 점유하는 세션이라면 팀 QoS인가요? (`qos`로 내 QoS 확인)
- [ ] 기본 QoS로 실행하는 긴 잡이라면 선점에 대비해 체크포인트를 남기나요?
- [ ] GPU 잡이라면 파티션, CPU, 메모리를 직접 지정하지 않았나요? (메모리를 적으면 제출이 거부됩니다)
- [ ] AI 에이전트가 제출한다면 그 에이전트에 [AI 에이전트 규칙](ai-agents.md)을 넣었나요?

실제 명령 예시는 [잡 레시피](../guide/job-recipes.md)를 보세요.
