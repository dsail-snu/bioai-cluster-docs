# 클러스터 사용 규정

여러 사람이 클러스터를 함께 편하게 쓰기 위한 약속입니다. 사용자와 AI 에이전트 모두 지켜 주세요.

!!! info "처음이라면 한 번 읽어 주세요"
    잡 하나가 다른 사람의 연구 일정에 영향을 줄 수 있습니다.
    아래 핵심 요약부터 읽어 보시고, 궁금한 점은 편하게 문의해 주세요. -> [도움 받기](../help.md)

터미널에서 `usage`를 실행하면 같은 규칙과 내 현황이 나옵니다. 규칙 이름은 영어로 표시됩니다.

## 핵심 요약

1. **모든 계산은 `sbatch`로 제출**하세요. 대화형 잡은 제출할 때 거부됩니다.
2. **GPU는 실제로 쓸 때만** 요청하세요. GPU를 점유하기만 하는 잡은 금지입니다. <!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->은 자동으로 취소됩니다.
3. **SSH 키를 등록**해 접속하세요. 비밀번호를 여러 번 틀리면 접속 IP가 차단됩니다.
4. **계정마다 `/home`과 `/data`에 스토리지 한도**가 있습니다. 한도를 초과하면 그 공간에 파일을 더 쓸 수 없고 새 잡도 제출할 수 없습니다.
5. AI 에이전트(Claude Code, Codex CLI 등)를 쓰려면 에이전트에 **[AI 에이전트 규칙](ai-agents.md)을 먼저 넣어야** 합니다.
   에이전트가 한 일은 에이전트를 실행한 사용자가 책임집니다.

## 자동 조치 한눈에 보기 { #automatic }

클러스터의 자동 조치를 모았습니다. 자세한 기준은 마지막 열의 링크에 있습니다.

| 조치 | 조건 | 예방 방법 | 기준 |
|---|---|---|---|
| 잡 제출 거부 | 대화형 잡, 메모리 옵션 지정, 허용되지 않는 노드당 GPU 수 | `sbatch`로 제출, 메모리 옵션 생략, GPU 잡은 GPU 종류와 수만 지정 | [잡 제출 규칙](#jobs), [노드당 GPU 수](#gpu-per-node) |
| 잡 제출 거부 | 제출 잡 한도 도달 | 앞선 잡의 종료 대기, 필요 없는 잡 취소 | [제출 잡 한도](#submit) |
| 파일 쓰기와 새 잡 제출 거부 | 스토리지 한도 초과 | 필요 없는 파일 정리 | [스토리지 한도](#disk) |
| 새 잡 제출 거부, 로그인 차단 | 계정 종료일 경과 | 종료일 전에 파일 이전 | [계정 종료](#leave) |
| 잡 취소 | 할당받은 GPU 중 한 장이라도 일정 시간 미사용 | 실제로 쓸 만큼만 GPU 요청, 할당받은 GPU를 모두 사용 | [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](#gpu-idle) |
| 잡 취소, 로그인 노드 프로세스 종료 | 공유 스토리지가 느려진 동안 한 사람이 I/O를 과다 점유 | 작은 파일은 묶어서 읽기, 데이터는 잡의 `/tmp`에 풀어서 사용 | [공유 스토리지 I/O](#io) |
| 잡 종료 | `--time` 초과 | 소요 시간에 맞게 `--time` 지정, 체크포인트 저장 | [파티션](../reference/slurm.md#partitions), [QoS](../reference/slurm.md#qos) |
| 잡 중단 후 큐로 복귀 | 상위 QoS 잡의 선점 | 체크포인트 저장 | [선점](../reference/slurm.md#preemption) |
| 잡 취소 | 대기 중인 잡의 요청을 충족할 노드가 없음 | 파티션에 있는 자원만큼만 요청 | [<!-- BEGIN GENERATED: rule:unrunnable-job:title -->실행 불가 잡<!-- END GENERATED: rule:unrunnable-job:title -->](#unrunnable-job) |
| 잡 취소 | 의존성 조건 충족 불가(선행 잡 실패 등) | 선행 잡의 성공 여부 확인 | [잡이 끝날 때](#job-end) |
| 프로세스 종료 | 잡 밖에서 GPU 사용, 컴퓨팅 노드의 잡 밖에서 프로세스 실행 | 모든 계산은 잡 안에서 실행 | [잡 밖 GPU 프로세스](#gpu-outside-job), [잡 밖 프로세스](#process-outside-job) |
| 컨테이너 삭제 | 컴퓨팅 노드의 잡 밖에서 컨테이너 실행 | 컨테이너는 잡 안에서 실행 | [잡 밖 컨테이너](#containers) |
| SSH 접속 거부 | 내 잡이 없는 컴퓨팅 노드에 접속 | 내 잡이 실행 중인 노드에만 접속 | [컴퓨팅 노드 접속](../start/connect.md#compute-nodes) |
| 남은 프로세스 종료, 임시 파일 삭제 | 노드에서 내 마지막 잡 종료 | 보관할 결과는 잡 안에서 `/home`, `/data`에 저장 | [잡이 끝날 때](#job-end) |
| 이미지 캐시 삭제 | 컴퓨팅 노드의 이미지 캐시 장기 미사용, 노드 디스크 부족 | 자주 쓰는 이미지는 파일로 저장 | [<!-- BEGIN GENERATED: rule:container-cache:title -->컨테이너 이미지 정리<!-- END GENERATED: rule:container-cache:title -->](#container-cache) |
| CPU 속도 제한, 프로세스 종료 | 로그인 노드 한도 초과 | 무거운 계산은 `sbatch`로 제출 | [로그인 노드 한도](#login) |
| 프로그램 종료 | 로그인 노드에서 Slurm 명령을 짧은 간격으로 계속 실행, 공유 스토리지에서 `du` 같은 용량 측정 실행 | `sq -i <초>`, `usage storage` 사용 | [로그인 노드 과부하 프로그램](#login-load) |
| 파일 쓰기 거부 | 로그인 노드의 `/tmp`, `/var/tmp` 한도 초과 | 큰 임시 파일은 잡의 `/tmp`, `/data`에 저장 | [로그인 노드 한도](#login) |
| 임시 파일 삭제 | 로그인 노드의 `/tmp`, `/var/tmp` 파일 장기 미사용, 마지막 접속 종료(`/dev/shm`) | 보관할 파일은 `/home`, `/data`에 저장 | [로그인 노드 한도](#login) |
| 새 SSH 접속 차단 | 단시간에 새 SSH 접속 과다 | 한 접속에서 여러 명령 실행, 연결 재사용 | [SSH 접속 빈도](#ssh-rate) |
| 접속 IP 차단 | 비밀번호 반복 오류 | SSH 키 등록 | [접속 보안](#security) |
| 외부 접속 거부 | 단시간에 외부의 한 주소로 새 접속 과다 | 연결 재사용 | [외부 새 접속 빈도](#outbound-connections) |
| 프로세스 종료, 접속 차단 | 터널 프로그램 실행 | SSH 포트 포워딩 사용 | [터널 프로그램](#tunnel) |
| 잡 시작 보류, 잡 취소 | 클러스터 점검 | 점검 전에 끝나도록 `--time` 지정 | [점검과 GPU 진단](#maintenance) |
| 잡 시작 보류 | 잡이 없는 GPU 노드의 정기 진단 | 불필요(몇 분 안에 완료) | [점검과 GPU 진단](#maintenance) |

잡이 취소된 이유는 [잡 기록](../guide/troubleshooting.md#cancelled)에서, 규칙별 내 현황은 `usage`에서 확인하세요. 조치가 잘못되었다면 -> [이의 신청](#appeal)

최근 <!-- BEGIN GENERATED: policy:actions_days -->7<!-- END GENERATED: policy:actions_days -->일 동안 나에게 적용된 자동 조치는 로그인할 때 화면에 나옵니다. 언제든 <!-- BEGIN GENERATED: command:usage:actions -->`usage actions`<!-- END GENERATED: command:usage:actions -->로 다시 볼 수 있습니다.

## 잡 제출 규칙 { #jobs }

--8<-- "job-rules.md"

### <!-- BEGIN GENERATED: rule:running-limits:title -->실행 자원 한도<!-- END GENERATED: rule:running-limits:title --> { #running }

<!-- BEGIN GENERATED: rule:running-limits -->
한 사람이 동시에 실행하는 잡 수와 자원에는 QoS마다 한도가 있습니다. 한도는 `qos`로 확인하세요. 한도에 도달하면 다음 잡은 실행 중인 잡이 끝날 때까지 **대기**합니다.
<!-- END GENERATED: rule:running-limits -->

QoS별 한도는 [QoS](../reference/slurm.md#qos) 표에 있습니다. 내가 쓰고 있는 자원은 <!-- BEGIN GENERATED: rule:running-limits:check -->`usage submit`<!-- END GENERATED: rule:running-limits:check -->으로 확인합니다.

### <!-- BEGIN GENERATED: rule:queued-jobs:title -->제출 잡 한도<!-- END GENERATED: rule:queued-jobs:title --> { #submit }

<!-- BEGIN GENERATED: rule:queued-jobs -->
대기 중인 잡과 실행 중인 잡을 합쳐 한 사람이 **200개**까지 제출할 수 있습니다. 배열 잡은 태스크 수만큼 셉니다.
<!-- END GENERATED: rule:queued-jobs -->
한도에 도달하면 앞선 잡이 끝난 뒤에 제출하거나, 필요 없는 잡을 취소하세요. 내 잡 수는 <!-- BEGIN GENERATED: rule:queued-jobs:check -->`usage submit`<!-- END GENERATED: rule:queued-jobs:check -->으로 확인합니다.

### <!-- BEGIN GENERATED: rule:gpu-per-node:title -->노드당 GPU 수<!-- END GENERATED: rule:gpu-per-node:title --> { #gpu-per-node }

GPU는 파티션마다 정해진 수로만 요청할 수 있습니다. 다른 수를 요청하면 제출이 거부됩니다.

<!-- BEGIN GENERATED: policy:gpus_by_partition -->
- `h100x8`: 8
- `h100x4`: 4
- `h200`: 4, 8
<!-- END GENERATED: policy:gpus_by_partition -->

!!! tip "파티션과 QoS가 처음이라면"
    개념은 [파티션](../reference/slurm.md#partitions)과 [QoS](../reference/slurm.md#qos)에서 설명합니다.
    파티션별로 남은 자원은 `sq`, 내가 쓸 수 있는 QoS와 한도는 `qos`로 확인합니다.

## GPU 사용

### <!-- BEGIN GENERATED: rule:gpu-idle:title -->GPU 유휴 잡<!-- END GENERATED: rule:gpu-idle:title --> { #gpu-idle }

--8<-- "gpu-idle.md"

내 잡의 GPU 사용률은 <!-- BEGIN GENERATED: rule:gpu-idle:check -->`usage gpu`<!-- END GENERATED: rule:gpu-idle:check -->로 확인합니다.

!!! danger "GPU를 점유하기만 하는 잡"
    **계산 없이 GPU를 점유하기만 하는 잡은 모든 QoS에서 금지**입니다. 그동안 다른 사람이 GPU를 쓸 수 없기 때문입니다.
    `sleep`, `tail -f /dev/null`처럼 계산하지 않는 잡과 요청을 기다리기만 하는 서버(Jupyter, vLLM, SGLang 등)가 해당합니다.
    발견하면 즉시 취소하고, 반복하면 이용을 제한합니다.

### <!-- BEGIN GENERATED: rule:gpu-outside-job:title -->Slurm 잡 밖 GPU 프로세스<!-- END GENERATED: rule:gpu-outside-job:title --> { #gpu-outside-job }

GPU를 쓰는 프로그램은 Slurm 잡 안에서만 실행하세요.

<!-- BEGIN GENERATED: rule:gpu-outside-job -->
Slurm 잡 밖에서 GPU를 쓰는 것은 **금지**입니다. 발견하는 즉시 프로세스를 자동으로 종료합니다.
<!-- END GENERATED: rule:gpu-outside-job -->

### <!-- BEGIN GENERATED: rule:process-outside-job:title -->컴퓨팅 노드의 Slurm 잡 밖 프로세스<!-- END GENERATED: rule:process-outside-job:title --> { #process-outside-job }

<!-- BEGIN GENERATED: rule:process-outside-job -->
컴퓨팅 노드에서는 모든 프로세스를 Slurm 잡 안에서만 실행하세요. 잡 밖에서 프로세스(컨테이너 포함)를 실행하는 것은 **금지**입니다. 발견하는 즉시 자동으로 종료합니다.
<!-- END GENERATED: rule:process-outside-job -->

### 실행 중인 잡의 노드에 접속하기 { #실행-중인-잡의-노드에-들어가야-할-때 }

잡 상태를 확인하거나 디버깅할 때는 `ssh <노드 이름>`으로 잡이 실행 중인 노드에 접속하거나
`srun --jobid=<JOBID> --overlap --pty bash`로 잡 안에서 셸을 여세요. 두 방법 모두 잡이 할당받은 자원만 씁니다.
이렇게 연 셸에서는 잡과 관계없는 계산을 실행하지 마세요. -> [컴퓨팅 노드 접속](../start/connect.md#compute-nodes)

### 잡이 끝날 때 { #job-end }

- 보관할 결과는 잡 안에서 `/home`이나 `/data`에 저장하세요. 노드에서 내 마지막 잡이 끝나면 남은 프로세스와 SSH 접속이 모두 종료되고,
  `/tmp`와 `/dev/shm`의 내 파일과 공유 메모리도 삭제됩니다.
- 선행 잡 실패 등으로 의존성(`--dependency`) 조건을 충족할 수 없으면 대기 중인 잡이 바로 취소됩니다.

### <!-- BEGIN GENERATED: rule:unrunnable-job:title -->실행 불가 잡<!-- END GENERATED: rule:unrunnable-job:title --> { #unrunnable-job }

<!-- BEGIN GENERATED: rule:unrunnable-job -->
Slurm이 요청을 받아들일 노드가 없다고 판정한 잡(대기 사유 `BadConstraints`)은 실행되지 않습니다. 클러스터 구성이 바뀌어 요청한 GPU 타입이나 노드가 없어지면 이렇게 됩니다. CPU 잡이 쓸 수 있는 CPU 수가 요청보다 적어졌을 때도 같습니다. 이런 잡은 **1시간** 뒤 자동으로 취소합니다. 제출한 뒤에 클러스터 설정이 바뀌어 실행할 수 없게 된 잡은 먼저 실행할 수 있는 다른 파티션으로 옮기고, 그런 파티션이 없으면 취소합니다. 요청을 바꿔 다시 제출하세요.
<!-- END GENERATED: rule:unrunnable-job -->

### 규정 우회 행위 { #deception }

아래 행위는 금지입니다. 발견하면 잡을 즉시 취소하고, 관리자 검토를 거쳐 이용을 영구히 제한합니다.

- 실제 계산 없이 GPU를 쓰는 것처럼 꾸미는 행위
- 프로세스 이름 위장
- 다른 사람의 계정 사용

<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job --> 검사를 피하려고 만든 인위적인 부하는 실제 계산으로 인정하지 않으며, 만드는 것 자체가 위반입니다.

시스템 감시를 우회해 자원을 점유하거나 할당받지 않은 자원을 쓰는 행위도 금지이며, 발견하면 조치합니다.

## 접속 보안 { #security }

비밀번호 대입 공격을 막기 위해, 로그인 노드에서 **비밀번호를 여러 번 틀린 IP는 자동으로 차단**합니다.

- SSH 키를 등록하면 비밀번호 없이 접속할 수 있습니다. -> [SSH 키 등록](../start/connect.md#ssh-key)
- 차단된 IP로는 관리자가 해제할 때까지 접속할 수 없습니다.
- 차단이 맞는지는 [오류 메시지](../guide/troubleshooting.md#ban)로 확인하세요.
- 차단되었다면 <!-- BEGIN GENERATED: bot:unban -->관리자에게 해제를 요청하세요.<!-- END GENERATED: bot:unban --> -> [도움 받기](../help.md)
- 접속 주소와 포트(`<로그인 주소>`, `<SSH 포트>`)는 [로그인 배너](../start/connect.md#banner)에서 확인하세요.

### <!-- BEGIN GENERATED: rule:ssh-rate:title -->SSH 접속 빈도<!-- END GENERATED: rule:ssh-rate:title --> { #ssh-rate }

여러 명령은 한 번 접속해서 모두 실행하고, 자주 접속한다면 `ControlMaster`로 연결을 재사용하세요.
명령마다 새로 접속하면 로그인 노드가 느려져 모두가 불편합니다. -> [접속하기](../start/connect.md)

<!-- BEGIN GENERATED: rule:ssh-rate -->
한 사람이 새 SSH 접속을 **10분에 100번** 넘게 열면 **10분 동안 새 접속이 차단**됩니다. 24시간 안에 다시 차단되면 차단 시간이 2배씩 늘어나 최대 24시간까지 길어집니다. 차단된 동안 계속 시도해도 늘어납니다. 이미 열어 둔 접속은 끊기지 않습니다.
<!-- END GENERATED: rule:ssh-rate -->
내 접속 수는 <!-- BEGIN GENERATED: rule:ssh-rate:check -->`usage`<!-- END GENERATED: rule:ssh-rate:check -->로 확인합니다.

### 학교 보안 장비의 차단 { #campus-ssh-limit }

학교 밖에서 접속할 때는 새 SSH 접속을 1분에 30번 미만으로 유지하세요. 학교 보안 장비는 클러스터와 별도로
**한 주소에서 새 SSH 접속이 1분에 60번을 초과하면** 그 주소를 자동으로 차단합니다.
차단되면 같은 주소를 쓰는 사람이 모두 접속할 수 없고, 클러스터 관리자도 바로 해제할 수 없습니다.

- 차단 기준은 데이터 양이 아니라 **새 접속 횟수**입니다. 파일마다 `scp`를 따로 실행하면 파일 수만큼 새로 접속하게 됩니다.
- 여러 파일은 `scp`나 `rsync` 한 번으로 보내거나 `tar`로 묶어서 보내세요. 자주 접속한다면 `ControlMaster`로 연결을
  재사용하세요. -> [데이터 옮기기](../guide/storage.md#transfer)
- 자동화 스크립트와 AI 에이전트도 마찬가지입니다. 접속에 실패하면 간격을 점점 늘리면서 정해 둔 횟수까지만 재시도하세요.
  AI 에이전트의 재시도 규칙은 [AI 에이전트 규칙](ai-agents.md)에 있습니다.

### <!-- BEGIN GENERATED: rule:outbound-connections:title -->외부 새 접속 빈도<!-- END GENERATED: rule:outbound-connections:title --> { #outbound-connections }

클러스터에서 외부 서버에 접속할 때도 여러 명령은 한 번 접속해서 모두 실행하고, 자주 접속하는 서버에는 연결을 재사용하세요(SSH는 `ControlMaster`).
짧은 시간에 새 접속을 여러 번 열지 마세요.

<!-- BEGIN GENERATED: rule:outbound-connections -->
한 사람이 클러스터에서 외부의 같은 주소로 새 접속을 **1분에 20번** 넘게 열면 초과한 접속은 거부됩니다. SSH를 포함해 웹(HTTP, HTTPS)이 아닌 모든 접속에 적용됩니다. 외부의 TCP 25번 포트로는 접속할 수 없습니다.
<!-- END GENERATED: rule:outbound-connections -->

### <!-- BEGIN GENERATED: rule:tunnel:title -->터널 프로그램<!-- END GENERATED: rule:tunnel:title --> { #tunnel }

내 PC에서 클러스터의 서비스에 접속할 때는 터널 프로그램 대신 SSH 포트 포워딩을 쓰세요.

<!-- BEGIN GENERATED: rule:tunnel -->
cloudflared, ngrok, VS Code Tunnel 같은 터널 프로그램은 **금지**입니다. 접속을 차단하고, 실행된 프로그램은 즉시 자동으로 종료합니다. Tailscale은 사용할 수 있습니다.
<!-- END GENERATED: rule:tunnel -->

### 외부 접속 { #exposed-port }

<!-- BEGIN GENERATED: policy:ports -->
클러스터에서 연 포트에는 외부에서 접속할 수 없습니다. 노트북이나 추론 서버에는 **SSH 포트 포워딩**으로 접속하세요. 혼자 쓰는 서버라면 `127.0.0.1`로 여세요. 다른 주소로 열면 클러스터의 다른 사용자도 접속할 수 있습니다.
<!-- END GENERATED: policy:ports -->

Jupyter에 안전하게 접속하는 방법은 [Jupyter](../guide/job-recipes.md#jupyter)를 참고하세요.

## <!-- BEGIN GENERATED: rule:login-limits:title -->로그인 노드 한도<!-- END GENERATED: rule:login-limits:title --> { #login }

로그인 노드는 모두가 함께 쓰므로 **사용자별 자원 한도**가 있습니다. <!-- BEGIN GENERATED: login:limits -->로그인 노드에서는 한 사람이 CPU 16개, 메모리 32 GiB, 프로세스 4,096개까지 쓸 수 있습니다. `/tmp`와 `/var/tmp`에는 합쳐서 50 GiB, 파일 100만 개까지 저장할 수 있습니다.<!-- END GENERATED: login:limits -->

- VS Code로 코드를 편집하거나 AI 에이전트를 쓰는 등 가벼운 작업에는 충분합니다.
- 학습 같은 무거운 계산은 로그인 노드에서 실행하지 말고 **`sbatch`로 제출**하세요. -> [첫 잡 제출하기](../start/first-job.md)
- 원격 편집에는 **VS Code Remote-SSH**를 쓰세요. VS Code Tunnel은 [터널 프로그램](#tunnel)이므로 금지입니다.
- 한도를 넘으면 자원마다 다르게 제한됩니다.
    - **CPU**: 속도 저하
    - **메모리**: 초과한 프로세스 종료
    - **프로세스 수**: 새 프로세스 실행 불가

<!-- BEGIN GENERATED: login:private_dirs -->
로그인 노드의 `/tmp`, `/var/tmp`는 사용자마다 따로 쓰므로 다른 사용자의 파일이 보이지 않습니다.
<!-- END GENERATED: login:private_dirs -->

- **용량과 파일 수 한도**: `/tmp`와 `/var/tmp` 한도는 로그인 노드마다 따로 계산합니다. 한도를 초과하면 파일을 쓸 때
  `Disk quota exceeded` 오류가 납니다. 큰 임시 파일은 잡의 `/tmp`나 `/data`에 저장하세요.
- **`/dev/shm`**: 이곳의 파일은 메모리에 저장되며, 크기만큼 메모리 한도를 차지합니다.
- **자동 삭제**: `/tmp`는 10일, `/var/tmp`는 30일 동안 쓰지 않은 파일을 삭제합니다. `/dev/shm`의 내 파일은 그 노드에서 마지막 접속을
  끊을 때 삭제합니다. 보관할 파일은 `/home`이나 `/data`에 저장하세요.

내 CPU, 메모리, 프로세스 수와 `/tmp`, `/var/tmp` 사용량은 <!-- BEGIN GENERATED: rule:login-limits:check -->`usage login-node`<!-- END GENERATED: rule:login-limits:check -->로 확인합니다.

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

자동으로 종료합니다. 내 프로세스 중 정리 대상이 있는지는 `usage`로 확인하세요.
<!-- END GENERATED: rule:login-leftovers -->

### <!-- BEGIN GENERATED: rule:login-load:title -->로그인 노드 과부하 프로그램<!-- END GENERATED: rule:login-load:title --> { #login-load }

<!-- BEGIN GENERATED: rule:login-load -->
스케줄러와 파일 서버는 모든 사용자가 함께 씁니다. 로그인 노드에서 이 둘에 큰 부하를 주는 프로그램은 정리합니다.

| 대상 | 기준 | 조치 | 대신 사용할 명령 |
|---|---|---|---|
| Slurm 명령(`squeue`, `sinfo`, `sacct` 등)을 계속 실행하는 프로그램 | 같은 조회를 **2초**에 한 번보다 자주, **10분** 동안 계속 | 자동 종료 | `sq -i <초>` |
| 공유 스토리지에서 `du`, `ncdu`, `dust`처럼 폴더 크기를 재는 프로그램 (cron 같은 예약 작업 제외) | **1분** 이상 실행 | 자동 종료 | `usage storage` |

자동으로 종료합니다.
<!-- END GENERATED: rule:login-load -->

최근에 종료된 프로그램은 <!-- BEGIN GENERATED: command:usage:actions -->`usage actions`<!-- END GENERATED: command:usage:actions -->로 확인합니다.

## <!-- BEGIN GENERATED: rule:disk:title -->스토리지 한도<!-- END GENERATED: rule:disk:title --> { #disk }

계정별 스토리지 한도는 아래와 같습니다.

| 공간 | 계정당 용량 | 계정당 파일 수 |
|---|---|---|
| `/home` | <!-- BEGIN GENERATED: quota:/home:block_hard -->5 TiB<!-- END GENERATED: quota:/home:block_hard --> | <!-- BEGIN GENERATED: quota:/home:inode_hard -->2,500만 개<!-- END GENERATED: quota:/home:inode_hard --> |
| `/data` | <!-- BEGIN GENERATED: quota:/data:block_hard -->50 TiB<!-- END GENERATED: quota:/data:block_hard --> | <!-- BEGIN GENERATED: quota:/data:inode_hard -->1억 개<!-- END GENERATED: quota:/data:inode_hard --> |

- `/home`과 `/data` 중 한 곳이라도 용량이나 파일 수 한도를 초과하면 **그 공간에 파일을 더 쓸 수 없고 새 Slurm 잡도 제출할 수 없습니다**. 실행 중인 잡은 계속 실행됩니다.
- 사용량을 한도 아래로 줄이면 파일 쓰기와 잡 제출이 다시 가능합니다.
- 파일 수가 많다면 작은 파일을 **묶음**(tar, WebDataset, HDF5, Parquet)으로 합치세요. -> [공유 스토리지 I/O 줄이기](../guide/storage.md#io)
- 경로별 사용량은 <!-- BEGIN GENERATED: rule:disk:check -->`usage storage`<!-- END GENERATED: rule:disk:check -->로 확인합니다. -> [스토리지와 데이터](../guide/storage.md#quota)

### 한도 예외 { #disk-exception }

논문 마감이 2주 안으로 다가왔거나 졸업 요건을 채워야 하는 등 **급하게 공간이 꼭 필요한 경우에만** 한도를 일시적으로 늘려 드립니다.

- **대상 공간**: `/data`
- **예외 한도**: 기본 한도의 <!-- BEGIN GENERATED: quota:exception:factor -->1.5<!-- END GENERATED: quota:exception:factor -->배인 **<!-- BEGIN GENERATED: quota:/data:exception -->75 TiB<!-- END GENERATED: quota:/data:exception -->**
- **기간**: **최대 <!-- BEGIN GENERATED: quota:exception:days -->60<!-- END GENERATED: quota:exception:days -->일**
- **인원**: 동시 **최대 <!-- BEGIN GENERATED: quota:exception:people -->5<!-- END GENERATED: quota:exception:people -->명**, 연구실별 **최대 <!-- BEGIN GENERATED: quota:exception:per_team -->1<!-- END GENERATED: quota:exception:per_team -->계정**

먼저 `usage storage`로 사용량을 확인하고 필요 없는 파일을 정리해 주세요. 그래도 부족하면 아래 내용을 적어 관리자에게 메일로 신청해 주세요. -> [도움 받기](../help.md)

- 이름
- 계정(로그인 아이디)
- 연구실
- 기간(최대 <!-- BEGIN GENERATED: quota:exception:days -->60<!-- END GENERATED: quota:exception:days -->일)
- 이유
- `usage storage`의 출력

예외가 적용되면 `usage storage`에 늘어난 한도와 끝나는 날짜가 나옵니다.

## <!-- BEGIN GENERATED: rule:io-heavy:title -->공유 스토리지 I/O 과다 점유<!-- END GENERATED: rule:io-heavy:title --> { #io }

공유 스토리지는 모두가 함께 씁니다. 한 사람이 I/O를 과다 점유하면 다른 사람의 잡이 느려지므로, 아래 기준에 따라 잡을 자동으로 취소하고 로그인 노드 프로세스를 자동으로 종료합니다.

<!-- BEGIN GENERATED: rule:io-heavy -->
**I/O 점유율**은 `/data`, `/home`에서 모두가 읽고 쓴 데이터의 양과 파일을 열거나 만드는 등의 작업 횟수 중 내 잡과 로그인 노드 프로세스가 차지하는 비율(둘 중 큰 값)입니다. 최근 15분 평균 점유율이 **30% 이상**이면서 `/data`, `/home` 응답이 **0.1초**보다 느린 컴퓨팅 노드가 **3대 이상** 있으면 **과다 점유**로 봅니다.

최근 **3시간** 동안 과다 점유한 시간을 더해 **1시간**이 되면, 내 잡과 로그인 노드 프로세스 중 점유율이 높은 것부터 내 점유율이 30% 미만이 될 때까지 자동으로 취소합니다. 로그인 셸과 `tmux`처럼 접속을 유지하는 프로세스는 취소하지 않습니다.
<!-- END GENERATED: rule:io-heavy -->

내 I/O는 <!-- BEGIN GENERATED: rule:io-heavy:check -->`usage io`<!-- END GENERATED: rule:io-heavy:check -->로 확인하세요. -> [공유 스토리지 I/O 줄이기](../guide/storage.md#io)

## <!-- BEGIN GENERATED: rule:membership-end:title -->계정 종료<!-- END GENERATED: rule:membership-end:title --> { #leave }

종료일이 있는 계정은 종료일 다음 날부터 새 잡을 제출할 수 없습니다. 실행 중인 잡은 계속 실행됩니다.
내 종료일은 `usage submit`의 `Account end` 줄에서 확인하세요. `no end date`는 종료일이 없다는 뜻입니다.
로그인은 종료일 <!-- BEGIN GENERATED: policy:leave_grace_days -->14<!-- END GENERATED: policy:leave_grace_days -->일 뒤부터 차단되니 그 전에 파일을 옮겨 주세요.
<!-- BEGIN GENERATED: bot:leave -->졸업 등으로 계정을 정리할 때는 관리자에게 알려 주세요.<!-- END GENERATED: bot:leave -->

## 컨테이너

사용 방법은 [컨테이너 가이드](../guide/containers.md)를 참고하세요.

### <!-- BEGIN GENERATED: rule:container-outside-slurm:title -->컴퓨팅 노드의 Slurm 잡 밖 컨테이너<!-- END GENERATED: rule:container-outside-slurm:title --> { #containers }

<!-- BEGIN GENERATED: rule:container-outside-slurm -->
컨테이너는 Slurm 잡 안에서만 실행하세요. 잡 밖에서 컨테이너를 실행하는 것은 **금지**입니다. 발견하는 즉시 자동으로 삭제하며, 볼륨은 그대로 둡니다.
<!-- END GENERATED: rule:container-outside-slurm -->

### <!-- BEGIN GENERATED: rule:container-cache:title -->컨테이너 이미지 정리<!-- END GENERATED: rule:container-cache:title --> { #container-cache }

자주 쓰는 이미지는 `.sqsh`나 `.sif` 파일로 `/home`이나 `/data`에 저장해 두세요.

<!-- BEGIN GENERATED: rule:container-cache -->
각 노드에 받아 둔 컨테이너 이미지(Enroot, Podman)는 **7일** 동안 쓰지 않으면 자동으로 삭제합니다. 디스크 사용률이 **80%**를 넘으면 오래 쓰지 않은 것부터 삭제합니다. 사용 중인 이미지는 삭제하지 않습니다.
<!-- END GENERATED: rule:container-cache -->

삭제된 이미지는 다시 내려받을 수 있습니다. -> [컨테이너 가이드](../guide/containers.md)

## 점검과 GPU 진단 { #maintenance }

- **점검 전**: `--time` 기준으로 점검 전에 끝나지 않는 잡은 점검이 끝날 때까지 대기합니다. 점검 시각은 `scontrol show res`로 확인합니다.
- **점검 시작**: 점검에 필요한 범위에서 실행 중인 잡을 취소하고, 필요하면 로그인 접속도 종료합니다.
- **GPU 진단**: 잡이 없는 GPU 노드를 매주 몇 분 동안 진단합니다. 진단하는 동안에는 새 잡이 시작되지 않습니다.
  두 번 통과하지 못한 노드에는 관리자가 확인할 때까지 잡을 할당하지 않습니다. 잡이 실행 중인 노드는 진단하지 않습니다.

## 대시보드

노드와 GPU 상태를 확인하는 방법은 [모니터링 가이드](../guide/monitoring.md)를 참고하세요.

## AI 사용 규정

AI 코딩 에이전트(Claude Code, Codex CLI 등)는 로그인 노드에서 쓸 수 있습니다. 쓰기 전에 모든 에이전트에
**[AI 에이전트 규칙](ai-agents.md)을 넣어야** 합니다. 규칙이 필요한 이유와 넣는 방법도 같은 페이지에 있습니다.

- 에이전트가 한 일은 에이전트를 실행한 사용자가 책임집니다.
- 다른 사용자를 방해하는 행위는 사람과 에이전트 모두 **금지**이며, 어기면 이용이 제한될 수 있습니다.
    - 남보다 먼저 쓰려고 GPU를 미리 점유하는 행위
    - 할당받은 GPU를 쓰지 않거나 예약만 해 두는 행위
    - 스케줄러와 클러스터의 검사를 속이거나 방해하는 행위

## 위반 시 조치

| 행위 | 조치 |
|---|---|
| GPU를 점유하기만 하는 잡 | 즉시 취소, 반복 시 이용 제한 |
| <!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job --> | 자동 취소 |
| Slurm 잡 밖 GPU 프로세스, 컴퓨팅 노드의 잡 밖 프로세스와 컨테이너 | 즉시 자동 종료 |
| 규정 우회 행위, 다른 사람의 계정 사용, 시스템 감시 우회 | 잡 취소, 관리자 검토 후 이용 영구 제한 |
| 비밀번호 반복 오류 | 접속 IP 차단 |
| 공유 스토리지 I/O 과다 점유 | 자동 취소 |
| 스토리지 한도 초과 | 그 공간의 파일 쓰기와 새 잡 제출 거부 |
| AI 에이전트 규칙 위반 | 잡 종료, 이용 제한 가능 |

## 이의 신청 { #appeal }

자동 조치가 잘못되었다고 생각하면 아래 내용을 적어 관리자에게 메일을 보내 주세요. -> [도움 받기](../help.md)

- 잡 ID, 노드, 발생 시각
- 상황을 보여 주는 자료(예: [취소된 이유](../guide/troubleshooting.md#cancelled)를 확인하는 `sacct` 명령의 출력, `usage`의 출력)
- 잘못된 조치라고 생각하는 이유

잘못된 조치로 확인되면 관리자가 기준을 바로잡습니다. 취소된 잡과 종료된 프로세스는 복구할 수 없으니 다시 실행해 주세요.

## 제출 전 체크리스트

- [ ] 대화형 잡이 아니라 `sbatch`로 제출
- [ ] GPU 잡에는 GPU 종류와 파티션이 허용하는 노드당 GPU 수만 지정
- [ ] 메모리 옵션(`--mem` 등) 생략
- [ ] `--time`을 실제 소요 시간에 가깝게 지정
- [ ] `low`로 실행하는 긴 잡은 선점에 대비해 체크포인트 저장
- [ ] 할당받은 GPU를 실제로 사용(GPU를 점유하기만 하는 잡은 금지)
- [ ] `/home`과 `/data` 사용량이 한도 이내(`usage storage`로 확인)
- [ ] 입력 파일은 `/home`이나 `/data`에 저장(내 PC와 로그인 노드의 `/tmp`는 잡에서 보이지 않음)
- [ ] `--output`에 지정한 디렉터리(예: `logs/`)를 미리 생성(없으면 로그 없이 바로 실패)
- [ ] 잡이 끝나면 `seff <JOBID>`로 CPU와 메모리 효율을 확인하고 다음 요청량 조정
- [ ] AI 에이전트로 제출한다면 에이전트에 [AI 에이전트 규칙](ai-agents.md) 추가

명령 예시는 [잡 레시피](../guide/job-recipes.md)를 참고하세요.
