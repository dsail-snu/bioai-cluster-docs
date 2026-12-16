# 클러스터 사용 규정

!!! warning "모든 사용자가 반드시 숙지해야 합니다"
    규정을 몰라서 생긴 불이익은 구제해 드리기 어렵습니다.
    한 사람의 부주의가 다른 사람들의 연구 일정에 큰 지장을 줄 수 있습니다. 함께 쓰는 환경임을 배려해 주세요.

모든 사용자와 AI 에이전트가 지켜야 하는 클러스터 사용 규정입니다. 지금 유효한 규정은 이 페이지에 있고, 예외는 없습니다.
<!-- BEGIN GENERATED: service:notify -->
규정에 따른 자동 조치(잡 취소, 프로세스 종료, 파일 정리, 접속 차단)는 **알림 없이** 이루어집니다. 미리 알려 드리지 않으니, 이 규정 페이지가 안내입니다. 내 현황은 `usage`로 보실 수 있습니다.
<!-- END GENERATED: service:notify -->

`usage`는 같은 규칙을 터미널에서 영어 이름으로 보여 줍니다.

## 핵심 요약

1. **모든 계산은 `sbatch`로 제출하는 배치 잡**으로 하세요. 대화형 잡은 제출할 때 거부됩니다.
2. **GPU는 실제로 쓰는 잡에만** 받으세요. GPU를 잡아 두기만 하는 잡은 예외 없이 금지이고, 쓰지 않는 GPU를 받은 잡은 알림 없이 취소됩니다.
3. **SSH 키를 반드시 등록**하세요. 비밀번호를 여러 번 틀리면 접속 IP가 차단됩니다.
4. **계정마다 `/home`과 `/data`에 스토리지 한도**가 있습니다. 넘으면 그곳에 더 쓸 수 없고 새 잡도 제출할 수 없습니다.
5. **AI 에이전트(Claude Code, Codex CLI 등)는 쓸 수 있지만, 그 에이전트에 [AI 에이전트 규칙](ai-agents.md)을 반드시 넣어야 합니다.**
   에이전트가 실행한 모든 일의 책임은 **전적으로 그 에이전트를 실행한 사용자**에게 있습니다.

## 자동 조치 한눈에 보기 { #automatic }

클러스터가 사람의 손을 거치지 않고 하는 조치를 모두 모았습니다. 기준과 수치는 "자세히"의 절에 있습니다.

| 조치 | 언제 | 피하려면 | 자세히 |
|---|---|---|---|
| 잡 제출 거부 | 대화형 잡, 메모리 옵션을 적은 잡, 그 파티션이 받지 않는 노드당 GPU 수 | `sbatch`로, 메모리 옵션 없이, GPU 잡은 GPU 종류와 수만 적어 제출 | [잡 제출 규칙](#jobs), [노드당 GPU 수](#gpu-per-node) |
| 잡 제출 거부 | 제출해 둔 잡이 한도에 이름 | 앞의 잡이 끝나기를 기다리거나 필요 없는 잡을 취소 | [제출 잡 한도](#submit) |
| 쓰기 거부, 새 잡 제출 보류 | 스토리지 한도에 이름 | 공간을 비우기 | [스토리지 한도](#disk) |
| 새 잡 제출 보류, 로그인 차단 | 계정 종료일이 지남 | 종료일 전에 파일을 옮기기 | [계정 종료](#leave) |
| 잡 취소 | 잡이 받은 GPU를 정해진 시간 넘게 쓰지 않음 | GPU를 실제로 쓰는 계산만 GPU 잡으로 | [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](#gpu-idle) |
| 잡 종료 | 잡이 `--time`을 넘김 | 실제 시간에 맞춘 `--time`과 체크포인트 | [파티션](../reference/slurm.md#partitions), [QoS](../reference/slurm.md#qos) |
| 잡을 큐로 되돌림 | 더 높은 QoS의 잡에 선점됨 | 체크포인트를 남기기 | [선점](../reference/slurm.md#preemption) |
| 잡 취소 | 의존성 조건을 끝내 채울 수 없게 됨 | 앞의 잡이 성공해야 하는 조건이면 그 잡을 먼저 확인 | [잡이 끝날 때](#job-end) |
| 프로세스 종료 | 잡 밖에서 GPU를 쓰는 프로세스, 컴퓨팅 노드에서 잡 밖에 실행한 프로세스 | 모든 계산을 잡 안에서 | [잡 밖 GPU 프로세스](#gpu-outside-job), [잡 밖 프로세스](#process-outside-job) |
| 컨테이너 삭제 | 컴퓨팅 노드에서 잡 밖에 실행한 컨테이너 | 컨테이너도 잡 안에서 | [잡 밖 컨테이너](#containers) |
| SSH 접속 거부 | 내 잡이 없는 컴퓨팅 노드에 접속 | 내 잡이 실행 중인 노드에만 접속 | [컴퓨팅 노드 접속](../start/connect.md#compute-nodes) |
| 남은 프로세스 종료, 임시 파일 삭제 | 한 노드에서 내 마지막 잡이 끝남 | 남길 결과는 잡 안에서 `/home`이나 `/data`에 쓰기 | [잡이 끝날 때](#job-end) |
| 이미지 캐시 삭제 | 컴퓨팅 노드의 내 컨테이너 이미지 캐시를 오래 쓰지 않았거나 그 디스크가 참 | 다시 받으면 됩니다. 자주 쓰는 이미지는 파일로 저장 | [노드의 이미지 캐시](#container-cache) |
| CPU 속도 제한, 프로세스 종료 | 로그인 노드 한도를 넘김 | 무거운 계산은 `sbatch`로 | [로그인 노드 한도](#login) |
| 임시 파일 삭제 | 로그인 노드의 `/tmp`, `/var/tmp`에서 오래 손대지 않은 파일, 마지막 접속을 끊을 때의 `/dev/shm` | 남길 파일은 `/home`이나 `/data`에 | [로그인 노드 한도](#login) |
| 새 SSH 접속 차단 | 짧은 시간에 새 SSH 접속을 너무 많이 엶 | 한 접속에서 여러 명령, 연결 재사용 | [SSH 접속 빈도](#ssh-rate) |
| 접속 IP 차단 | 비밀번호를 여러 번 틀림 | SSH 키 등록 | [접속 보안](#security) |
| 외부 접속 거부 | 밖의 한 주소로 새 접속을 짧은 시간에 너무 많이 엶 | 연결 재사용 | [외부 새 접속 빈도](#outbound-connections) |
| 프로세스 종료, 접속 차단 | 터널 프로그램 실행 | SSH 포트 포워딩 | [터널 프로그램](#tunnel) |
| 잡 시작 보류, 잡 취소 | 점검 | 점검 전에 끝나는 `--time` | [점검과 GPU 진단](#maintenance) |
| 잡 시작 보류 | 잡이 없는 GPU 노드의 정기 진단 | 없음. 진단은 몇 분이면 끝납니다 | [점검과 GPU 진단](#maintenance) |

조치가 잘못되었다고 보시면 [이의 신청](#appeal)을 해 주세요.

## 잡 제출 규칙 { #jobs }

모든 잡은 반드시 아래 규칙을 따라야 합니다.

--8<-- "job-rules.md"

### <!-- BEGIN GENERATED: rule:queued-jobs:title -->제출 잡 한도<!-- END GENERATED: rule:queued-jobs:title --> { #submit }

<!-- BEGIN GENERATED: rule:queued-jobs -->
대기 중인 잡과 실행 중인 잡을 합쳐 한 사람이 **200개**까지 제출해 둘 수 있습니다. 배열 잡은 작업 하나하나를 셉니다.
<!-- END GENERATED: rule:queued-jobs -->
앞의 잡이 끝나거나 필요 없는 잡을 취소하면 다시 제출할 수 있습니다. 내 잡 수는 <!-- BEGIN GENERATED: rule:queued-jobs:check -->`usage submit`<!-- END GENERATED: rule:queued-jobs:check -->으로 봅니다.

### <!-- BEGIN GENERATED: rule:gpu-per-node:title -->노드당 GPU 수<!-- END GENERATED: rule:gpu-per-node:title --> { #gpu-per-node }

GPU 파티션마다 잡 하나가 한 노드에서 받는 GPU 수가 정해져 있습니다. 다른 수는 제출할 때 거부됩니다.

<!-- BEGIN GENERATED: policy:gpus_by_partition -->
- `h100x4`: 4
- `h100x8`: 8
- `h200`: 4, 8
<!-- END GENERATED: policy:gpus_by_partition -->

!!! tip "파티션과 QoS가 무엇인지 모르겠다면"
    `sq`는 파티션별로 남은 자원을, `qos`는 내가 쓸 수 있는 QoS와 한도를 보여 줍니다.
    배경 설명은 [Slurm 레퍼런스: 파티션](../reference/slurm.md#partitions)과 [QoS](../reference/slurm.md#qos)를 보세요.

## GPU 사용

### <!-- BEGIN GENERATED: rule:gpu-idle:title -->GPU 유휴 잡<!-- END GENERATED: rule:gpu-idle:title --> { #gpu-idle }

--8<-- "gpu-idle.md"

<!-- BEGIN GENERATED: rule:gpu-idle:criterion -->GPU 사용률이 **5% 이하**이면 쓰지 않는 것으로 셉니다.<!-- END GENERATED: rule:gpu-idle:criterion --> 내 잡의 GPU 사용률은 <!-- BEGIN GENERATED: rule:gpu-idle:check -->`usage gpu`<!-- END GENERATED: rule:gpu-idle:check -->로 봅니다.

!!! danger "GPU를 잡아 두기만 하는 잡"
    `sleep`, `tail -f /dev/null`처럼 아무것도 하지 않는 잡, 내 요청이 올 때까지 기다리기만 하는 추론 서버처럼 **GPU를 잡아 두기만 하는
    잡은 예외 없이 금지**입니다. 어느 QoS로 낸 잡이든 같습니다. 발견하면 바로 취소하고, 되풀이하면 이용을 제한합니다.

### <!-- BEGIN GENERATED: rule:gpu-outside-job:title -->Slurm 잡 밖 GPU 프로세스<!-- END GENERATED: rule:gpu-outside-job:title --> { #gpu-outside-job }

GPU를 쓰는 프로세스는 Slurm 잡 안에서만 실행하세요.

<!-- BEGIN GENERATED: rule:gpu-outside-job -->
Slurm 잡 밖에서 GPU를 쓰는 프로세스는 **금지**이며, 발견하면 바로 자동 종료합니다. 관리자에게 알립니다.
<!-- END GENERATED: rule:gpu-outside-job -->

### <!-- BEGIN GENERATED: rule:process-outside-job:title -->컴퓨팅 노드의 Slurm 잡 밖 프로세스<!-- END GENERATED: rule:process-outside-job:title --> { #process-outside-job }

<!-- BEGIN GENERATED: rule:process-outside-job -->
컴퓨팅 노드에서는 Slurm 잡 안에서만 실행하세요. 컴퓨팅 노드에서 Slurm 잡 밖에서 실행하는 프로세스는(컨테이너 포함) **금지**이며, 발견하면 바로 자동 종료합니다.
<!-- END GENERATED: rule:process-outside-job -->

### 실행 중인 잡의 노드에 들어가야 할 때

작업 현황을 보거나 디버깅하려고 잡이 실행 중인 노드에 들어가야 한다면, 그 노드에 `ssh <노드 이름>`으로 접속하거나
`srun --jobid=<JOBID> --overlap --pty bash`로 그 잡 안에 셸을 여세요. 어느 쪽이든 그 셸은 그 잡에 속해서 그 잡이 받은 자원만 씁니다. 그 셸에서 잡과 상관없는 계산을 새로 띄우지 마세요. -> [컴퓨팅 노드 접속](../start/connect.md#compute-nodes)

### 잡이 끝날 때 { #job-end }

- 한 노드에서 내 마지막 잡이 끝나면, 그 노드에 남은 내 프로세스와 SSH 접속은 모두 끝나고, 그 노드의 `/tmp`와 `/dev/shm`에 남은 내 파일과 공유 메모리도 지워집니다.
  남길 결과는 잡 안에서 `/home`이나 `/data`에 쓰세요.
- 의존성(`--dependency`)을 건 잡은, 앞의 잡이 실패하는 등으로 조건을 끝내 채울 수 없게 되면 기다리지 않고 바로 취소됩니다.

### 규정을 피하는 행위 { #deception }

GPU를 쓰는 것처럼 보이게 하는 인위적인 연산이나 주기적 부하, 프로세스 이름 위장, 다른 사람 계정의 사용은 모두 규정을 피하는 행위입니다.
<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job --> 검사를 피하려고만 만든 인위적인 부하는 실제 계산이 아니므로, 그런 부하를 만드는 것 자체가 위반입니다.
해당 잡은 바로 취소하고, 관리자 검토 뒤 이용을 영구히 제한합니다.

이 밖에 **시스템 감시를 우회**해 자원을 점유하거나 **할당받지 않은 자원을 쓰면**, 예외 없이 엄중히 조치합니다.

## 접속 보안 { #security }

보안을 위해 로그인 노드에는 **무차별 대입 방어**가 늘 동작합니다.

- **비밀번호를 여러 번 틀리면 접속 IP가 차단**되고, 관리자가 풀 때까지 그 IP로는 접속할 수 없습니다. 차단 기준은 공개하지 않습니다.
- 차단되었다면 <!-- BEGIN GENERATED: bot:unban -->관리자에게 해제를 요청해 주세요.<!-- END GENERATED: bot:unban --> -> [도움 받기](../help.md)
- **반드시 SSH 키를 등록**해 비밀번호 없이 접속하세요. -> [SSH 키 등록 방법](../start/connect.md)
- 접속 주소와 포트는 계정을 받을 때 관리자가 알려 드립니다 (`<로그인 주소>`, `<SSH 포트>`).

### <!-- BEGIN GENERATED: rule:ssh-rate:title -->SSH 접속 빈도<!-- END GENERATED: rule:ssh-rate:title --> { #ssh-rate }

명령 하나마다 SSH 접속을 새로 열면 로그인 노드의 모든 사용자가 느려집니다. 여러 명령은 한 접속에서 실행하고, 같은 서버에 자주 접속해야 하면 연결을 다시 쓰세요(`ControlMaster`). -> [접속하기](../start/connect.md)

<!-- BEGIN GENERATED: rule:ssh-rate -->
한 사람이 **10분 동안 새 SSH 접속을 100번** 넘게 열면 새 접속이 **10분 동안 차단**됩니다. 차단 중에 계속 시도하면 최대 60분까지 늘어납니다. 열려 있는 접속은 유지됩니다.
<!-- END GENERATED: rule:ssh-rate -->
내 접속 수는 <!-- BEGIN GENERATED: rule:ssh-rate:check -->`usage login-node`<!-- END GENERATED: rule:ssh-rate:check -->로 봅니다.

### 학교 보안 장비의 차단 { #campus-ssh-limit }

클러스터와 별도로, 학교의 보안 장비도 밖에서 들어오는 SSH 접속을 셉니다. **밖의 한 주소에서 1분에 새 SSH 접속이 60번 넘게**
들어오면 장비가 그 주소를 자동으로 차단합니다. 그 주소를 쓰는 모든 사람이 함께 막히고, 해제는 클러스터 관리자가 바로 할 수
없습니다. 1분에 30번 아래로 지켜 주세요.

- 차단 기준은 보낸 데이터의 양이 아니라 **새 접속의 수**입니다. 파일마다 `scp`를 따로 실행하면 파일 수만큼 접속이 생깁니다.
- 여러 파일은 한 번의 `scp`나 `rsync`로 보내거나, `tar`로 묶어서 보내세요. 같은 서버에 자주 접속하면 `ControlMaster`로 연결을
  다시 쓰세요. -> [데이터 옮기기](../guide/storage.md#transfer)
- 자동화 스크립트와 AI 에이전트도 같습니다. 실패한 접속을 짧은 간격으로 끝없이 다시 시도하지 말고, 간격을 점점 늘리고 횟수에
  상한을 두세요. AI 에이전트가 지킬 규칙은 [AI 에이전트 규칙](ai-agents.md)에 있습니다.

### <!-- BEGIN GENERATED: rule:outbound-connections:title -->외부 새 접속 빈도<!-- END GENERATED: rule:outbound-connections:title --> { #outbound-connections }

클러스터에서 밖의 서버로 새 접속을 짧은 시간에 여러 번 열지 마세요. 여러 명령은 한 접속에서 실행하고, 같은 서버에 자주 접속해야 하면 연결을 다시 쓰세요(SSH는 `ControlMaster`).

<!-- BEGIN GENERATED: rule:outbound-connections -->
한 사람이 클러스터에서 밖의 같은 주소로 웹(HTTP, HTTPS) 말고 SSH를 비롯한 새 접속을 **1분에 20번** 넘게 열면, 넘는 접속은 거부됩니다. 밖의 TCP 25번 포트로는 접속할 수 없습니다.
<!-- END GENERATED: rule:outbound-connections -->

### <!-- BEGIN GENERATED: rule:tunnel:title -->터널 프로그램<!-- END GENERATED: rule:tunnel:title --> { #tunnel }

내 PC에서 클러스터의 서비스에 접속할 때는 클러스터 밖의 서비스로 통로를 여는 터널 프로그램 대신 SSH 포트 포워딩을 쓰세요.

<!-- BEGIN GENERATED: rule:tunnel -->
cloudflared, ngrok, VS Code Tunnel 같은 터널 프로그램은 **금지**이며, 접속을 차단하고 실행하면 바로 자동 종료합니다. 관리자에게 알립니다. Tailscale은 사용할 수 있습니다.
<!-- END GENERATED: rule:tunnel -->

### 외부 접속 { #exposed-port }

<!-- BEGIN GENERATED: policy:ports -->
노트북이나 추론 서버에는 **SSH 포트 포워딩**으로 접속하세요. 혼자 쓰는 서버는 `127.0.0.1`로 여세요. 다른 주소로 열면 클러스터의 다른 사용자가 접속할 수 있습니다.
<!-- END GENERATED: policy:ports -->

Jupyter를 안전하게 여는 방법은 [Jupyter](../guide/job-recipes.md#jupyter)에 있습니다.

## <!-- BEGIN GENERATED: rule:login-limits:title -->로그인 노드 한도<!-- END GENERATED: rule:login-limits:title --> { #login }

로그인 노드는 모두가 함께 쓰는 접속 지점입니다. 안정성을 위해 **사용자별 자원 한도**가 걸려 있습니다. <!-- BEGIN GENERATED: login:limits -->로그인 노드에서는 한 사람이 CPU 16개, 메모리 32 GiB, 프로세스 4,096개까지 쓸 수 있습니다.<!-- END GENERATED: login:limits -->

- VS Code 접속, 코드 편집, AI 에이전트, 가벼운 작업에는 지장이 없는 수준입니다.
- **학습 같은 무거운 계산은 반드시 `sbatch`로 컴퓨팅 노드에 제출**하세요. -> [첫 잡 제출하기](../start/first-job.md)
- 원격 편집은 **VS Code Remote-SSH**를 쓰세요. VS Code Tunnel은 [터널 프로그램](#tunnel)이라 금지입니다.
- CPU는 한도를 넘으면 느려지고, 메모리 한도를 넘는 프로세스는 종료되며, 프로세스 수 한도를 넘으면 새 프로세스를 띄울 수 없습니다.

<!-- BEGIN GENERATED: login:private_dirs -->
**2026-12-14(월) 05:10부터** 로그인 노드의 `/tmp`, `/var/tmp`는 사용자마다 따로 있습니다. 서로의 파일은 보이지 않습니다.
<!-- END GENERATED: login:private_dirs -->
로그인 노드의 `/tmp`, `/var/tmp`에서 오래 손대지 않은 파일은 자동으로 지워지고, `/dev/shm`의 내 파일은 그 노드의 마지막 접속을 끊을 때 지워집니다. 남길 파일은 `/home`이나 `/data`에 두세요.

내 사용량은 <!-- BEGIN GENERATED: rule:login-limits:check -->`usage login-node`<!-- END GENERATED: rule:login-limits:check -->로 봅니다.

### <!-- BEGIN GENERATED: rule:login-leftovers:title -->로그인 노드 잔여 프로세스<!-- END GENERATED: rule:login-leftovers:title --> { #login-leftovers }

<!-- BEGIN GENERATED: rule:login-leftovers -->
로그인 노드에 남겨 둔 프로세스 가운데 쓰지 않는 것만 정리합니다. 이런 작업은 그대로 둡니다: 접속해서 쓰는 tmux나 screen 세션과 그 안의 모든 프로세스, 잡을 기다리는 `srun`이나 `salloc`, 로그인해 있는 동안의 에디터 서버, CPU를 쓰는 프로세스. CPU를 쓰지 않는다는 것은 그 프로세스와 하위 프로세스가 함께 코어 하나의 1% 미만을 계속 썼다는 뜻입니다.

- 로그인 세션이 하나도 없고 tmux나 screen, 에디터 서버 밖에서 CPU를 쓰지 않은 채 **24시간** 지난 프로세스: 자동 종료
- 에디터나 노트북 서버(VS Code, Cursor, JetBrains, Jupyter 등)로, 로그인 세션 없이 CPU를 쓰지 않은 채 **12시간** 지난 것과 그 하위 프로세스: 자동 종료
- tmux나 screen 세션으로, **30일** 동안 한 번도 접속(attach)하지 않았고 그 안에서 CPU도 쓰지 않은 것: 자동 종료
- tmux나 screen, 에디터 서버 밖에서 Ctrl-Z로 멈춘 채 **3일** 지난 프로세스: 자동 종료
- 부모 프로세스가 **1시간** 넘게 회수하지 않은 좀비 프로세스(부모에게 SIGCHLD 신호를 보냅니다): 자동 정리
- 로그인 기간이 끝난 계정의 모든 프로세스: 자동 종료

종료는 알림 없이 이루어집니다. 무엇이 해당하는지는 `usage`로 확인할 수 있습니다.
<!-- END GENERATED: rule:login-leftovers -->

## <!-- BEGIN GENERATED: rule:disk:title -->스토리지 한도<!-- END GENERATED: rule:disk:title --> { #disk }

계정마다 아래 스토리지 한도가 있습니다.

| 공간 | 계정당 한도 |
|---|---|
| `/home` | 3 TB |
| `/data` | 40 TB |

- 둘 가운데 한 곳이라도 한도를 넘으면 **그곳에 더 쓸 수 없고**, **새 Slurm 잡도 제출할 수 없습니다**. 실행 중인 잡은 계속 실행됩니다.
- 공간을 비워 한도 아래로 내려가면 다시 쓰고 제출하실 수 있습니다.
- 경로별 내 사용량은 <!-- BEGIN GENERATED: rule:disk:check -->`usage storage`<!-- END GENERATED: rule:disk:check -->로 봅니다. -> [스토리지와 데이터](../guide/storage.md#quota)

### 한도 예외 { #disk-exception }

논문 마감이 2주 안에 있거나 졸업 요건을 채워야 하는 경우처럼 **공간이 급하고 피할 수 없이 필요할 때만** 한도를 잠시 늘려 드립니다.

- `/data`만, 한도의 1.5배인 **60 TB**까지 늘릴 수 있습니다.
- 기간은 **최대 60일**입니다.
- 같은 때에 **최대 5명**, 연구실마다 **최대 1계정**까지입니다.

필요하면 관리자에게 메일로 아래를 적어 신청해 주세요. 주소는 계정을 받을 때 함께 알려 드립니다. -> [도움 받기](../help.md)

- 이름
- 계정, 곧 로그인 아이디
- 연구실
- 기간, 최대 60일
- 이유

## <!-- BEGIN GENERATED: rule:membership-end:title -->계정 종료<!-- END GENERATED: rule:membership-end:title --> { #leave }

계정에 종료일이 정해져 있으면, 그다음 날부터 새 잡을 제출하실 수 없고 실행 중인 잡은 계속됩니다. 로그인은 종료일의 <!-- BEGIN GENERATED: policy:leave_grace_days -->14<!-- END GENERATED: policy:leave_grace_days -->일 뒤부터 막힙니다. 그 전에 파일을 옮겨 주세요.
<!-- BEGIN GENERATED: bot:leave -->졸업 등으로 계정을 정리하실 때는 관리자에게 알려 주세요.<!-- END GENERATED: bot:leave -->

## 컨테이너

컨테이너 사용법은 [컨테이너 가이드](../guide/containers.md)를 보세요.

### <!-- BEGIN GENERATED: rule:container-outside-slurm:title -->컴퓨팅 노드의 Slurm 잡 밖 컨테이너<!-- END GENERATED: rule:container-outside-slurm:title --> { #containers }

<!-- BEGIN GENERATED: rule:container-outside-slurm -->
컨테이너는 Slurm 잡 안에서 실행하세요. 잡 밖의 컨테이너는 **금지**이며, 발견하면 바로 자동 삭제합니다(볼륨은 남습니다). 관리자에게 알립니다.
<!-- END GENERATED: rule:container-outside-slurm -->

### 노드의 이미지 캐시 { #container-cache }

컴퓨팅 노드의 로컬 디스크에 남은 내 Enroot 이미지 캐시와 Podman 저장소는, 오래 쓰지 않았거나 그 디스크가 차면 오래 쓰지 않은 것부터 자동으로 지워집니다.
쓰고 있는 동안에는 지우지 않습니다. 지워진 이미지는 다시 받으면 되고, 자주 쓰는 이미지는 `.sqsh`나 `.sif` 파일로 `/home`이나 `/data`에 저장해 두세요. -> [컨테이너 가이드](../guide/containers.md)

## 점검과 GPU 진단 { #maintenance }

- 점검이 잡히면 시작 전부터 점검 예약이 노드를 잡아 둡니다. 점검 시작 전에 끝나지 않을 `--time`의 잡은 점검이 끝날 때까지 기다립니다.
  점검이 시작되면 점검에 필요한 만큼 실행 중인 잡이 취소되고, 필요하면 로그인 접속도 끊깁니다. 점검 시각은 `scontrol show res`로 봅니다.
- 매주 잡이 없는 GPU 노드는 몇 분 동안 GPU 진단을 받습니다. 그동안 그 노드에는 잡이 시작되지 않고, 진단을 두 번 통과하지 못한 노드는 관리자가 확인할 때까지 잡을 받지 않습니다.
  실행 중인 잡이 있는 노드는 진단하지 않습니다.

## 대시보드

노드와 GPU 상태 확인은 [모니터링 가이드](../guide/monitoring.md)를 보세요.

## AI 사용 규정

AI 코딩 에이전트(Claude Code, Codex CLI 등)는 로그인 노드에서 쓸 수 있습니다. 다만 에이전트는 사람보다 훨씬 빠르게, 지치지 않고
명령을 반복합니다. 접속 재시도를 끝없이 되풀이하면 접속한 IP가 차단되고, 스케줄러 조회를 몰아서 보내면 모든 사람의 잡 제출과 조회가
느려집니다. 에이전트가 GPU 잡을 열어 둔 채 다음 지시를 기다리면 그동안 다른 사람이 그 GPU를 쓰지 못합니다.

그래서 사용하는 모든 에이전트에 **[AI 에이전트 규칙](ai-agents.md)을 반드시 넣어야** 합니다. 넣는 방법은 그 페이지 첫머리에 있습니다.
에이전트가 실행한 모든 일의 책임은, 규칙을 어긴 일까지 **전적으로 그 에이전트를 실행한 사용자**에게 있습니다.
GPU를 먼저 쓰려고 미리 잡아 두기, GPU를 놀리거나 예약만 해 두기, 스케줄러와 클러스터의 검사를 속이거나 방해하기처럼
다른 사용자를 방해하는 일은 사람이 하든 에이전트가 하든 **엄격히 금지**되며 제재 대상입니다.

## 위반 시 조치

| 행위 | 결과 |
|---|---|
| GPU를 잡아 두기만 하는 잡 | 바로 취소, 되풀이하면 이용 제한 |
| <!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job --> | 알림 없이 자동 취소 |
| Slurm 잡 밖 GPU 프로세스, 컴퓨팅 노드의 잡 밖 프로세스와 컨테이너 | 바로 자동 종료 |
| 규정을 피하는 행위, 다른 사람 계정 사용, 시스템 감시 우회 | 잡 취소, 관리자 검토 뒤 이용 영구 제한 |
| 비밀번호 반복 오류 | 접속 IP 차단 |
| 스토리지 한도 초과 | 그 공간의 쓰기와 새 잡 제출 거부 |
| AI 에이전트 규칙 위반 | 해당 잡 종료, 클러스터 이용 제한 가능 |

## 이의 신청 { #appeal }

자동 조치가 잘못되었다고 보시면 관리자에게 메일로 알려 주세요. 주소는 계정을 받을 때 함께 알려 드립니다. -> [도움 받기](../help.md)

- 잡 ID, 노드, 일어난 시각
- `sacct -j <JOBID>`의 결과처럼 무엇이 일어났는지 보여 주는 것
- 잘못되었다고 보시는 이유

취소된 잡과 종료된 프로세스는 되살릴 수 없으니 다시 실행해 주세요. 잘못된 조치였다면 관리자가 그 기준을 바로잡습니다.

## 제출 전 체크리스트

- [ ] `sbatch`로 제출하나요? 대화형 잡은 거부됩니다.
- [ ] GPU 잡이라면 GPU 종류와 수만 적었나요? 노드당 GPU 수는 그 파티션이 받는 수인가요?
- [ ] 메모리 옵션(`--mem` 등)을 적지 않았나요?
- [ ] `--time`을 실제로 걸리는 시간에 가깝게 적었나요?
- [ ] `low`로 실행되는 긴 잡이라면 선점에 대비해 체크포인트를 남기나요?
- [ ] 잡이 받은 GPU를 실제로 쓰나요? GPU를 잡아 두기만 하는 잡은 금지입니다.
- [ ] `/home`과 `/data`의 내 사용량이 한도 안인가요? (`usage storage`)
- [ ] 입력 파일이 컴퓨팅 노드에서 보이는 `/home`이나 `/data`에 있나요? 내 PC나 로그인 노드의 `/tmp`는 잡에서 보이지 않습니다.
- [ ] `--output`에 적은 디렉터리(예: `logs/`)를 미리 만들었나요? 없으면 잡이 로그를 남기지 못하고 바로 실패합니다.
- [ ] 잡이 끝난 뒤 `seff <JOBID>`로 CPU와 메모리를 얼마나 썼는지 보고, 다음 잡의 요청을 맞추나요?
- [ ] AI 에이전트가 제출한다면 그 에이전트에 [AI 에이전트 규칙](ai-agents.md)을 넣었나요?

실제 명령 예시는 [잡 레시피](../guide/job-recipes.md)를 보세요.
