# DSAIL 클러스터 사용 가이드

<!-- BEGIN GENERATED: name:title_ko -->DSAIL 클러스터<!-- END GENERATED: name:title_ko -->를 처음 쓰는 사람도 따라 할 수 있게 만든 안내 문서입니다. 여러 사람이 한정된 GPU를 나눠 쓰고, 자원(GPU, CPU)은 [Slurm](https://slurm.schedmd.com/)이 나눠 줍니다.
GPU 서버에 SSH로 붙어 코드를 직접 실행하지 않습니다. **Slurm에 작업을 제출하면 Slurm이 빈 GPU를 찾아 할당해 줍니다.**

!!! info "먼저 읽어 주세요"
    클러스터를 쓰기 전에 [사용 규정](policy/rules.md)을 한 번 읽어 주세요. 규정에 맞지 않는 잡과 프로세스는 자동으로 종료될 수 있습니다.

## 클러스터를 한 문장으로

**로그인 노드에 SSH로 접속 -> 코드와 데이터 준비 -> Slurm에 작업 제출 -> Slurm이 빈 컴퓨팅 노드에 할당해 실행**

```text
  나 --SSH-->  로그인 노드
                 - 코드 편집, 가벼운 작업, 잡 제출 (sbatch / srun)
                 - GPU 없음. 무거운 연산 금지 (사용자별 자원 한도)
                      |
                      |  sbatch / srun (작업 제출)
                      v
               [ Slurm 스케줄러 ]  --할당-->  컴퓨팅 노드
                                              - 실제 GPU 연산이 실행되는 곳

  공유 스토리지: 홈 디렉터리(개인), 공용 소프트웨어, 스크래치(대용량 작업공간)
```

| 구분 | 역할 | 접속 방법 |
|------|---------|-----------|
| **로그인 노드** | 접속해서 코드를 짜고 잡을 제출하는 곳. GPU 없음 | SSH로 직접 접속 |
| **컴퓨팅 노드** | 실제 GPU, CPU 연산이 실행되는 곳 | Slurm으로 잡을 내서 사용. SSH는 **내 잡이 실행 중인 노드만** |
| **웹 대시보드** | 노드, GPU, 잡, 스토리지의 상태를 그래프로 보는 곳 | 브라우저 -> [웹 대시보드](guide/monitoring.md#웹-대시보드) |

스토리지 구성과 무엇을 어디에 둘지는 [스토리지와 데이터](guide/storage.md)에 있습니다.

## 처음이라면

아래 순서대로 읽어 주세요.

<!-- BEGIN GENERATED: section:start -->
- [접속하기](start/connect.md): 클러스터 계정을 처음 받으면 할 일입니다.
- [첫 GPU 잡 실행](start/first-job.md): 5분 만에 첫 GPU 잡을 실행해 봅니다.
- [Slurm 기초](start/slurm-basics.md): Slurm을 한 번도 써 보지 않은 사람을 위한 문서입니다.
<!-- END GENERATED: section:start -->

그다음은 [잡 레시피](guide/job-recipes.md)와 [Slurm 레퍼런스](reference/slurm.md)를 보세요.

## 꼭 기억할 네 가지

1. **GPU 타입을 항상 적으세요.** `--gres=gpu:<GPU 타입>:<개수>`처럼 씁니다. `<GPU 타입>`은 `sq` 또는 `sinfo -o "%G"`로 확인합니다.
2. **GPU 잡은 파티션, CPU 수, 메모리를 설정하지 마세요.** CPU와 메모리는 GPU 수에 비례해 충분히 자동으로 할당됩니다. 그보다 많이 잡으면 그 노드에 남은 GPU를 다른 사람이 쓰지 못합니다. CPU 전용 잡은 CPU 수를 필요한 만큼 지정해도 됩니다. -> [자동 할당과 라우팅](reference/slurm.md#자동-할당과-라우팅)
3. **무거운 작업은 로그인 노드에서 돌리지 마세요.** `srun`이나 `sbatch`로 컴퓨팅 노드에 제출하세요.
4. **GPU를 점유하는 인터랙티브 작업**(셸, 노트북, 대기 중인 서버)은 `high` QoS로 실행하고, 다 쓰면 즉시 반납하세요. -> [규정: 디버깅](policy/rules.md#디버깅)

## 도움이 필요하면

- 규정: [클러스터 사용 규정](policy/rules.md)
- 막혔을 때: [문제 해결](guide/troubleshooting.md)
- 질문과 문의: [도움 받기](help.md)

## 외부 참고 자료

- Slurm 공식 문서: <https://slurm.schedmd.com/documentation.html>
- Slurm 명령어 요약표: <https://slurm.schedmd.com/pdfs/summary.pdf>
