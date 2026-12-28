# 도움 받기

## 문의 안내

<!-- BEGIN GENERATED: chat:channels -->
| Slack 채널 | 용도 |
|---|---|
| `#infra-help` | 질문, 문제 신고, 요청 |
| `#infra-announce` | 공지: 규정 변경, 점검, 소프트웨어 업데이트 |
| `#infra-status-dsail` | 클러스터 상태: Daily GPU usage, Daily storage usage, Weekly GPU usage, Monthly GPU usage |
<!-- END GENERATED: chat:channels -->

문의하기 전에 [자주 묻는 질문과 문제 해결](guide/troubleshooting.md)에 같은 증상이 있는지 확인해 주세요.

<!-- BEGIN GENERATED: bot:section -->
## 봇으로 하는 신청

아래 항목은 Slack의 클러스터 봇으로 신청하세요.
명령은 어느 채널에서 입력해도 됩니다.

| 명령 | 역할 |
|---|---|
| `/dsail-cluster join` | 클러스터 계정 신청 |
| `/dsail-cluster leave` | 계정 정리 신청 (졸업 등), 계정과 파일 삭제 신청 |
| `/dsail-cluster unban` | 로그인 실패로 차단된 IP 주소 해제 신청 |
| `/dsail-cluster project` | 공동작업 폴더 신청 (관리: 홈 탭) |
| `/dsail-cluster data` | 공유 데이터(데이터셋, 모델, 컨테이너 이미지) 신청 |
| `/dsail-cluster quota` | 스토리지 한도 임시 증량 신청, 반납 |
| `/dsail-cluster usage` | 규칙별 내 현황 (로그인 노드의 `usage`와 같은 내용) |
| `/dsail-cluster help` | 명령 목록 |

관리자가 승인하면 봇이 DM으로 알려 드립니다. 봇의 홈 탭에서 내 신청과 공동작업 폴더를 확인할 수 있습니다.
<!-- END GENERATED: bot:section -->

## 문의할 때 함께 적을 것

- **잡 ID** (`JOBID`)
- **일어난 시각**
- **오류 메시지 전문** (요약하지 말고 그대로 복사)
- **시도한 것** (실행한 명령, 바꿔 본 것)

```bash
scontrol show job <JOBID>      # 실행 중이거나 막 끝난 잡
sacct -j <JOBID>               # 끝난 잡
```

## 급한 장애

클러스터 전체가 멈추는 것 같은 급한 장애는 <!-- BEGIN GENERATED: chat:help -->`#infra-help`<!-- END GENERATED: chat:help -->에 메시지를 올리고 관리자를 멘션해 주세요.

- 개인 메시지(DM) 대신 채널에 올려 주세요. 같은 문제를 겪는 사람도 답을 볼 수 있습니다.
- 처리 순서는 관리자가 정합니다.
