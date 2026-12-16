# 첫 GPU 잡 실행

5분 만에 첫 GPU 잡을 실행해 봅니다.

!!! note "시작 전에"
    SSH 키를 등록하고 로그인까지 마쳐 주세요. 아직이라면 [접속하기](connect.md)부터 보세요.
    AI 에이전트로 잡을 제출하려면 그 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)을 반드시 넣어야 합니다.

## 1. 자원 현황과 내 권한 보기

```bash
sq      # 큐, 사용자별 점유, 노드별 CPU/메모리/GPU 사용량 (내 잡은 ▌ 표시)
qos     # 내가 쓸 수 있는 QoS, 선점 관계, 우리 팀 몫이 얼마나 찼는지
```

아래 예시에 넣을 두 값을 여기서 확인합니다.

| 자리표시자 | 뜻 | 확인 방법 |
|-----------|-----|-----------|
| `<GPU 타입>` | 요청할 GPU 종류 | `sq` 또는 `sinfo -o "%G"` (예: `gpu:<GPU 타입>:<장수>` 형태로 보입니다) |
| `<팀 QoS>` | 내 팀의 QoS | `qos` (`▌`로 표시된 내 QoS 중 기본 QoS가 아닌 것) |

## 2. 배치 잡 제출

가장 기본이 되는 방식입니다. `train.sbatch` 파일을 만듭니다.

```bash
#!/bin/bash
#SBATCH --job-name=my-first-job
#SBATCH --gres=gpu:<GPU 타입>:1     # GPU 타입을 반드시 명시
#SBATCH --time=01:00:00            # 넉넉하되 현실적으로. 짧을수록 빨리 시작됩니다
#SBATCH --output=%x-%j.out         # 로그 파일 (%x=잡 이름, %j=잡 ID)

nvidia-smi
python train.py
```

제출하고 확인합니다.

```bash
sbatch train.sbatch            # 제출 -> "Submitted batch job <JOBID>"
squeue --me                    # 내 잡 상태 보기
cat my-first-job-<JOBID>.out   # 로그 확인
scancel <JOBID>                # 취소
```

`--qos`를 적지 않았으니 이 잡은 **기본 QoS**로 실행됩니다. 남는 자원으로 바로 시작할 수 있지만,
팀 QoS 잡에 **선점**되면 큐로 돌아가 처음부터 다시 실행됩니다. 오래 걸리는 잡은 체크포인트를 남기세요. -> [선점](../reference/slurm.md#선점)

## 3. GPU를 점유하는 인터랙티브 셸 { #3-gpu를-붙잡고-대화형으로-만지기-인터랙티브 }

인터랙티브 셸은 빠져나올 때까지 GPU를 점유하므로 규정의 **GPU를 점유하는 세션**입니다.
**팀 QoS**로 실행하고, 다 쓰면 바로 빠져나오세요. -> [규정: 디버깅](../policy/rules.md#디버깅)

```bash
srun --qos=<팀 QoS> --time=01:00:00 \
     --gres=gpu:<GPU 타입>:1 --pty bash -i

nvidia-smi
exit   # 끝나면 반드시 빠져나와 자원 반납
```

## 다음 단계

이어서 아래 순서로 읽어 보세요.

1. [Slurm 기초](slurm-basics.md): 개념, 용어, 자주 쓰는 명령
2. [잡 레시피](../guide/job-recipes.md): 복사해서 쓰는 배치 스크립트 모음
3. [컨테이너](../guide/containers.md): Docker 이미지를 Slurm 잡에서 실행
