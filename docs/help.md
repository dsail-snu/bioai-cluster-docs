# 도움 받기

## 직접 확인할 수 있는 것 { #self-check }

아래 내용은 로그인 노드에서 바로 확인할 수 있습니다.

| 알고 싶은 것 | 확인 방법 |
|---|---|
| 로그인 노드 주소, SSH 포트, 대시보드 주소 | `cat /etc/motd.d/*` -> [로그인 배너](start/connect.md#banner) |
| 잡이 시작되지 않는 이유 | `squeue --me` -> [대기 사유별 대처](guide/troubleshooting.md#pending) |
| 잡이 취소되거나 실패한 이유 | `sacct` -> [취소된 이유](guide/troubleshooting.md#cancelled) |
| 새 잡 제출 가능 여부, 내 계정 종료일 | `usage submit` |
| 규칙별 내 현황과 한도 | `usage` |
| 스토리지 사용량과 한도 | `usage storage` |
| 내가 쓸 수 있는 QoS와 한도 | `qos -m` |
| 중단 노드와 이유 | `sinfo -R` |
| 점검 시각 | `scontrol show res`(`No reservations`가 나오면 잡힌 점검 없음) |
| 설치된 소프트웨어 | `module spider <이름>` -> [직접 설치하는 소프트웨어](guide/modules.md#직접-설치하는-소프트웨어) |
| 비밀번호 변경 | `passwd` -> [비밀번호 바꾸기](start/connect.md#password) |

## 문의 안내

궁금한 점이나 문제, 요청할 일이 있으면 관리자에게 메일로 알려 주세요. 메일 주소는 계정을 발급할 때 알려 드립니다.

문의하기 전에 [자주 묻는 질문과 문제 해결](guide/troubleshooting.md)에 같은 증상이 있는지 확인해 주세요.

## 문의할 때 적을 내용 { #문의할-때-함께-적을-것 }

- **아이디**와 **잡 ID**(`JOBID`)
- **발생 시각**: 잡을 제출한 시각, 문제가 생긴 시각
- **잡 스크립트**: 비밀번호나 토큰은 지우고 첨부
- 관련 **파일 경로**와 **재현 순서**: 실행한 명령, 시도해 본 방법
- **오류 메시지 원문**과 아래 명령의 출력(요약하지 말고 그대로 복사)

```bash
scontrol show job <JOBID>      # 실행 중이거나 방금 끝난 잡
sacct -j <JOBID>               # 끝난 잡
usage                          # 규칙별 내 현황
```

!!! danger "보내지 마세요"
    비밀번호, 개인키, API 토큰, 개인정보, 민감한 연구 데이터는 메일에 넣지 마세요. 관리자는 비밀번호를 묻지 않습니다.

## 관리자에게 요청할 일

| 요청 | 적을 내용 |
|---|---|
| 새 계정 | 성명, 원하는 아이디, 지도교수, 소속 학과, 학번 또는 사번, 학교 메일, 주로 쓰는 메일, 전화번호 |
| 접속 IP 차단 해제 | 접속을 시도한 IP 주소와 시각, 오류 메시지. 확인 방법은 [접속 오류](guide/troubleshooting.md#ban) 참고 |
| 비밀번호 초기화 | 아이디. 현재 비밀번호를 알면 `passwd`로 직접 변경 |
| 스토리지 한도 예외 | 이름, 계정, 연구실, 기간, 이유, `usage storage`의 출력. 조건은 [한도 예외](policy/rules.md#disk-exception) 참고 |
| 여러 사람이 함께 쓸 소프트웨어 설치 | 이름, 버전, 설치 방법이나 공식 페이지 |
| 졸업 등으로 계정 정리 | 아이디, 정리할 날짜 |

계정을 정리하면 종료일 다음 날부터 새 잡을 제출할 수 없고, 종료일 <!-- BEGIN GENERATED: policy:leave_grace_days -->14<!-- END GENERATED: policy:leave_grace_days -->일 뒤부터 로그인할 수 없습니다.
남길 데이터는 그 전에 모두 옮겨 주세요. -> [계정 종료](policy/rules.md#leave)
