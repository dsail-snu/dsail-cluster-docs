# 접속하기

클러스터 계정을 처음 받으면 할 일입니다. 순서대로 따라 해 주세요.
<!-- BEGIN GENERATED: bot:join -->아직 계정이 없다면 Slack에서 `/dsail-cluster join`으로 신청하세요.<!-- END GENERATED: bot:join -->

!!! warning "AI 에이전트를 쓴다면"
    AI 에이전트로 접속하거나 전송하려면 그 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)을 반드시 넣어야 합니다.

## 접속 정보

계정을 발급할 때 관리자가 아래 정보를 알려 줍니다. 이 문서에서는 자리표시자로 씁니다.

| 항목 | 자리표시자 | 설명 |
|------|-----------|------|
| 로그인 노드 주소 | `<로그인 주소>` | SSH로 접속할 대상 |
| SSH 포트 | `<SSH 포트>` | 접속 위치(내부망, 외부망)에 따라 다를 수 있습니다 |
| 아이디 | `<아이디>` | 클러스터에서 쓰는 내 아이디 |

접속하면 **로그인 노드**에 들어갑니다. 여기서 코드를 편집하고 Slurm에 잡을 제출합니다.
GPU 연산은 로그인 노드가 아니라 Slurm이 할당한 **컴퓨팅 노드**에서 실행됩니다.

## SSH 키 등록

가장 먼저 해 주세요.

!!! warning "SSH 키가 꼭 필요한 이유"
    로그인 노드는 무차별 대입 공격을 늘 막고 있어, **비밀번호를 여러 번 틀리면 접속한 IP가 차단됩니다.**
    SSH 키로 비밀번호 없이 접속하세요.

### 1. 내 PC에서 SSH 키 만들기

이미 키가 있으면 건너뛰세요.

```bash
# 본인 PC(노트북, 데스크톱)의 터미널에서 실행
ssh-keygen -t rsa -b 4096 -C "you@example.com"
# 엔터를 몇 번 누르면 ~/.ssh/id_rsa(개인키)와 id_rsa.pub(공개키)가 생깁니다
```

### 2. 공개키를 클러스터에 등록

처음 받은 비밀번호는 본인만 아는 비밀번호로 바꿔야 쓸 수 있습니다. 먼저 터미널에서 `ssh`로 한 번 접속하세요.

```bash
ssh -p <SSH 포트> <아이디>@<로그인 주소>
```

받은 비밀번호를 한 번 더 묻고, 이어서 새 비밀번호를 두 번 묻습니다. 바꾸고 나면 접속이 끊깁니다. 그 전에는 `ssh-copy-id`, `scp`, VS Code 접속이 모두 거부됩니다.

이제 새 비밀번호로 공개키를 등록하세요.

```bash
ssh-copy-id -p <SSH 포트> <아이디>@<로그인 주소>
```

`ssh-copy-id`가 없거나 안 되면 공개키(`~/.ssh/id_rsa.pub`) 내용을 클러스터의 `~/.ssh/authorized_keys`에 직접 추가하세요.

### 3. 접속

```bash
ssh -p <SSH 포트> <아이디>@<로그인 주소>
```

### 4. `~/.ssh/config` 설정

꼭 해 두시길 권합니다. 내 PC의 `~/.ssh/config`에 아래를 넣어 두면 `ssh cluster` 한 줄로 접속됩니다.

```sshconfig
Host cluster
    HostName <로그인 주소>
    User <아이디>
    Port <SSH 포트>
    IdentityFile ~/.ssh/id_rsa
    IdentitiesOnly yes
    ServerAliveInterval 60
    ControlMaster auto
    ControlPath ~/.ssh/cm-%C
    ControlPersist 10m
```

`IdentityFile`에는 등록한 키의 개인키 파일을 적으세요(예: 전에 만든 키가 `id_ed25519`이면 `~/.ssh/id_ed25519`). `IdentitiesOnly yes`는 그 키만 보냅니다.
SSH 에이전트에 키가 많으면 맞는 키를 보내기 전에 접속이 끊기고, 그 접속은 로그인 실패로 셉니다.

`ControlMaster` 세 줄은 한 번 연 접속을 다시 쓰고, 마지막 창을 닫은 뒤에도 10분 동안 열어 둡니다. 창을 여러 개 열거나 `scp`를 할 때 새로 로그인하지 않아
빠르고, 로그인 노드와 네트워크의 부담도 줄어듭니다.

```bash
ssh cluster
```

!!! tip "IP가 차단됐을 때"
    <!-- BEGIN GENERATED: bot:unban -->`/dsail-cluster unban`으로 해제를 신청하세요.<!-- END GENERATED: bot:unban --> 풀린 뒤에는 꼭 SSH 키를 등록해 주세요. -> [도움 받기](../help.md)

## VS Code로 접속

- **VS Code Remote-SSH**는 위의 `~/.ssh/config`를 그대로 읽습니다. VS Code에서 `Remote-SSH: Connect to Host...` -> `cluster`를 선택하세요.
- **VS Code Tunnel은 금지이며 차단됩니다.** **Remote-SSH**를 쓰세요. -> [터널 프로그램](../policy/rules.md#tunnel)

## 로그인 노드 사용 규칙

로그인 노드는 **모두가 함께 쓰는 현관**입니다. 여기서 무거운 연산(학습, 대용량 전처리 등)을 돌리면 다른 사람의 접속과 편집까지 느려집니다.
그래서 <!-- BEGIN GENERATED: login:limits -->로그인 노드에서는 한 사람이 CPU 16개, 메모리 32 GiB, 프로세스 4,096개까지 쓸 수 있습니다.<!-- END GENERATED: login:limits -->

VS Code 접속, 코드 편집, 가벼운 디버깅은 이 한도 안에서 충분히 할 수 있습니다.
학습, 추론 같은 **실제 연산은 `srun`이나 `sbatch`로 컴퓨팅 노드에 제출**하세요. -> [Slurm 기초](slurm-basics.md)

| 해도 됨 | 하면 안 됨 |
|---------|-----------|
| 코드 편집, git, 가벼운 스크립트 | 로그인 노드에서 GPU 학습, 추론 실행 |
| `sbatch`, `srun`으로 잡 제출 | 로그인 노드에서 대용량 데이터 압축, 복사를 오래 실행 |
| 가벼운 빌드, 결과 확인 | `nohup python train.py &` 같은 백그라운드 연산 |

## 컴퓨팅 노드 접속: 내 잡이 실행 중인 노드만 { #계산-노드에는-내-잡이-도는-노드에만-접속할-수-있습니다 }

컴퓨팅 노드에는 **그 노드에서 내 잡이 실행 중인 동안에만** SSH로 접속할 수 있습니다.
접속한 셸은 그 잡에 속해 그 잡이 받은 CPU, 메모리, GPU만 쓰고, 잡이 끝나면 함께 끝납니다.

컴퓨팅 노드에서는 개인 사용자 서비스(`systemctl --user`, `~/.config/systemd/user`)가 실행되지 않습니다.
로그인 노드에서는 로그인해 있는 동안 실행되고 로그아웃하면 멈춥니다.

내 잡이 실행 중인 노드에 들어가 상태를 보려면 그 잡의 ID로 셸을 여세요. 노드 이름을 몰라도 되고, 여러 노드에
걸친 잡에서도 쓸 수 있습니다. 노드 이름을 알면(`sq`의 NODE 열) `ssh <노드 이름>`으로 접속해도 됩니다.

```bash
squeue --me                                      # 내 잡의 JOBID 확인
srun --jobid=<JOBID> --overlap --pty bash -i     # 그 잡이 실행 중인 노드에서 셸 열기
# 여기서 nvidia-smi, htop, py-spy 등으로 디버깅
```

!!! danger
    시스템 감시를 우회해 자원을 점유하거나 할당받지 않은 자원을 쓰면(예: 잡이 끝난 뒤에도 노드에 프로세스를 남기려는
    시도) **무관용 원칙**으로 조치합니다. -> [규정: 디버깅](../policy/rules.md#디버깅)

## 첫 접속 후 점검

접속했다면 아래 명령을 한 번 실행해 계정과 클러스터가 정상인지 확인하세요.

```bash
whoami; hostname              # 로그인 노드에 내 계정으로 들어왔는지
id                            # 소속 그룹 확인
sinfo                         # 노드 상태가 보이면 Slurm 정상
squeue                        # 현재 큐
qos                           # QoS별 한도, 선점 관계, 팀 몫
module avail 2>&1 | head      # 사용 가능한 소프트웨어 모듈
usage storage                 # 내 스토리지 사용량과 한도 (파일시스템별)
```

- `qos`에서 `▌`로 표시된 것이 내가 쓸 수 있는 QoS와 내 팀의 몫입니다. `low`, `high`와 **내 팀**이 표시되는지 확인하고, 보이지 않으면 관리자에게 문의해 주세요. -> [QoS 설명](../reference/slurm.md#qos)
- 모듈과 CUDA 환경 설정 -> [소프트웨어 모듈](../guide/modules.md)
- 공유 공간(`/home`, `/scratch`, `/sw`)과 그 쓰임 -> [스토리지와 데이터](../guide/storage.md)

## 다음 단계

- 바로 GPU 잡 실행 -> [첫 GPU 잡 실행](first-job.md)
- Slurm이 처음이라면 -> [Slurm 기초](slurm-basics.md)
- 규칙 확인 -> [클러스터 사용 규정](../policy/rules.md)
