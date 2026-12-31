!!! info "GPU를 점유한다는 것"
    인터랙티브 터미널, Jupyter Notebook, **요청을 기다리는 추론 서버**처럼 **GPU를 언제 쓸지 사용자가 직접 정하는 모든 상황**을 말합니다.
    단, **데이터 처리가 끝나면 스스로 자원을 반납하는 자동화 잡**은 여기에 들지 않습니다.

**GPU를 점유하는 세션의 규칙**

| # | 규칙 | 예시 |
|---|---|---|
| 1 | **`high` QoS**로 실행 | `--qos=high` |
| 2 | 다 쓰면 **즉시 반납** | 셸에서 `exit`, 또는 `scancel <JOBID>` |

<!-- BEGIN GENERATED: rule:sessions -->`srun`과 `salloc`으로 여는 GPU 세션은 `high` QoS로만 사용할 수 있습니다.<!-- END GENERATED: rule:sessions -->

```bash
# GPU를 점유하는 인터랙티브 셸
srun --qos=high --time=04:00:00 --gres=gpu:<GPU 타입>:1 --pty bash -i
```
