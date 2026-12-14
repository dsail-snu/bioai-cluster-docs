# 사용 규정

GPU는 모두가 함께 쓰는 자원입니다. 아래 규칙은 모든 사용자와 AI 에이전트에 똑같이 적용되며, 예외는 없습니다.

터미널 명령(`usage`, `sq`, `qos`)은 영어로 답합니다. 각 규칙 제목 옆 괄호 안이 `usage`에 나오는 이름입니다.

## 잡 제출 규칙 { #jobs }

--8<-- "job-rules.md"

### <!-- BEGIN GENERATED: rule:queued-jobs:title -->제출 잡 한도<!-- END GENERATED: rule:queued-jobs:title --> (<!-- BEGIN GENERATED: rule:queued-jobs:title_en -->Submitted job limit<!-- END GENERATED: rule:queued-jobs:title_en -->) { #submit }

<!-- BEGIN GENERATED: rule:queued-jobs -->
대기 중인 잡과 실행 중인 잡을 합쳐 한 사람이 **200개**까지 제출해 둘 수 있습니다. 배열 잡은 작업 하나하나를 셉니다.
<!-- END GENERATED: rule:queued-jobs -->
내 잡 수는 <!-- BEGIN GENERATED: rule:queued-jobs:check -->`usage submit`<!-- END GENERATED: rule:queued-jobs:check -->으로 봅니다.

## GPU 사용

### <!-- BEGIN GENERATED: rule:gpu-idle:title -->GPU 유휴 잡<!-- END GENERATED: rule:gpu-idle:title --> (<!-- BEGIN GENERATED: rule:gpu-idle:title_en -->Jobs leaving GPUs idle<!-- END GENERATED: rule:gpu-idle:title_en -->) { #gpu-idle }

--8<-- "gpu-idle.md"

<!-- BEGIN GENERATED: rule:gpu-idle:criterion -->GPU 사용률이 **5% 이하**이면 쓰지 않는 것으로 셉니다.<!-- END GENERATED: rule:gpu-idle:criterion --> 내 잡의 GPU 사용률은 <!-- BEGIN GENERATED: rule:gpu-idle:check -->`usage gpu`<!-- END GENERATED: rule:gpu-idle:check -->로 봅니다.

### <!-- BEGIN GENERATED: rule:gpu-outside-job:title -->Slurm 잡 밖 GPU 프로세스<!-- END GENERATED: rule:gpu-outside-job:title --> (<!-- BEGIN GENERATED: rule:gpu-outside-job:title_en -->GPU processes outside Slurm jobs<!-- END GENERATED: rule:gpu-outside-job:title_en -->) { #gpu-outside-job }

<!-- BEGIN GENERATED: rule:gpu-outside-job -->
Slurm 잡 밖에서 GPU를 쓰는 프로세스는 **금지**이며, 발견하면 바로 자동 종료합니다. 관리자에게 알립니다.
<!-- END GENERATED: rule:gpu-outside-job -->

### <!-- BEGIN GENERATED: rule:process-outside-job:title -->컴퓨팅 노드의 Slurm 잡 밖 프로세스<!-- END GENERATED: rule:process-outside-job:title --> (<!-- BEGIN GENERATED: rule:process-outside-job:title_en -->Processes outside Slurm jobs on compute nodes<!-- END GENERATED: rule:process-outside-job:title_en -->) { #process-outside-job }

<!-- BEGIN GENERATED: rule:process-outside-job -->
컴퓨팅 노드에서는 Slurm 잡 안에서만 실행하세요. 컴퓨팅 노드에서 Slurm 잡 밖에서 실행하는 프로세스는(컨테이너 포함) **금지**이며, 발견하면 바로 자동 종료합니다.
<!-- END GENERATED: rule:process-outside-job -->

### 규정을 피하려는 행위 { #deception }

GPU를 쓰는 것처럼 보이게 하는 인위적인 연산이나 주기적 부하, 판정 기준 바로 아래로 맞춘 부하, 프로세스 이름 위장,
다른 사람 계정의 사용은 모두 규정을 피하려는 행위로 봅니다. 해당 잡은 바로 취소하고, 관리자 검토 뒤 이용을 영구히 제한합니다.
코드 오류로 GPU가 놀다가 취소된 잡은 제재 대상이 아닙니다.

## 접속

### <!-- BEGIN GENERATED: rule:ssh-rate:title -->SSH 접속 빈도<!-- END GENERATED: rule:ssh-rate:title --> (<!-- BEGIN GENERATED: rule:ssh-rate:title_en -->SSH session rate<!-- END GENERATED: rule:ssh-rate:title_en -->) { #ssh-rate }

<!-- BEGIN GENERATED: rule:ssh-rate -->
한 사람이 **10분 동안 새 SSH 접속을 100번** 넘게 열면 새 접속이 **10분 동안 차단**됩니다. 차단 중에 계속 시도하면 최대 60분까지 늘어납니다. 열려 있는 접속은 유지됩니다.
<!-- END GENERATED: rule:ssh-rate -->

### <!-- BEGIN GENERATED: rule:outbound-connections:title -->외부 새 접속 빈도<!-- END GENERATED: rule:outbound-connections:title --> (<!-- BEGIN GENERATED: rule:outbound-connections:title_en -->Outbound connection rate<!-- END GENERATED: rule:outbound-connections:title_en -->) { #outbound-connections }

클러스터에서 밖의 서버로 새 접속을 짧은 시간에 여러 번 열지 마세요. SSH뿐 아니라 웹(80, 443) 말고 모든 포트에 해당합니다.
여러 명령은 한 접속에서 실행하고, 같은 서버에 자주 접속해야 하면 연결을 다시 쓰세요(SSH는 `ControlMaster`).

<!-- BEGIN GENERATED: rule:outbound-connections -->
한 사람이 클러스터에서 밖의 같은 주소로 웹(HTTP, HTTPS) 말고 SSH를 비롯한 새 접속을 **1분에 20번** 넘게 열면, 넘는 접속은 거부됩니다. 밖의 TCP 25번 포트로는 접속할 수 없습니다.
<!-- END GENERATED: rule:outbound-connections -->

### <!-- BEGIN GENERATED: rule:tunnel:title -->터널 프로그램<!-- END GENERATED: rule:tunnel:title --> (<!-- BEGIN GENERATED: rule:tunnel:title_en -->Tunnel programs<!-- END GENERATED: rule:tunnel:title_en -->) { #tunnel }

내 PC에서 클러스터의 서비스에 접속할 때는 클러스터 밖의 서비스로 통로를 여는 터널 프로그램 대신 SSH 포트 포워딩을 쓰세요.

<!-- BEGIN GENERATED: rule:tunnel -->
cloudflared, ngrok, VS Code Tunnel 같은 터널 프로그램은 **금지**이며, 접속을 차단하고 실행하면 바로 자동 종료합니다. 관리자에게 알립니다. Tailscale은 사용할 수 있습니다.
<!-- END GENERATED: rule:tunnel -->

## 로그인 노드

### <!-- BEGIN GENERATED: rule:login-limits:title -->로그인 노드 한도<!-- END GENERATED: rule:login-limits:title --> (<!-- BEGIN GENERATED: rule:login-limits:title_en -->Login node limits<!-- END GENERATED: rule:login-limits:title_en -->) { #login }

<!-- BEGIN GENERATED: login:limits -->
로그인 노드에서는 한 사람이 CPU 16개, 메모리 32 GiB, 프로세스 4,096개까지 쓸 수 있습니다.
<!-- END GENERATED: login:limits -->
학습 같은 무거운 계산은 로그인 노드에서 돌리지 않고 잡으로 내 주세요. 확인: <!-- BEGIN GENERATED: rule:login-limits:check -->`usage login-node`<!-- END GENERATED: rule:login-limits:check -->

## 스토리지

### <!-- BEGIN GENERATED: rule:disk:title -->스토리지 한도<!-- END GENERATED: rule:disk:title --> (<!-- BEGIN GENERATED: rule:disk:title_en -->Storage limit<!-- END GENERATED: rule:disk:title_en -->) { #disk }

<!-- BEGIN GENERATED: quota:section -->
사람마다 정해진 스토리지 한도는 없습니다. 사용량은 `usage storage`로 보실 수 있습니다.
<!-- END GENERATED: quota:section -->

## 컨테이너

컨테이너 사용법은 [컨테이너](../guide/containers.md)에 있습니다.

### <!-- BEGIN GENERATED: rule:container-outside-slurm:title -->컴퓨팅 노드의 Slurm 잡 밖 컨테이너<!-- END GENERATED: rule:container-outside-slurm:title --> (<!-- BEGIN GENERATED: rule:container-outside-slurm:title_en -->Containers outside Slurm jobs on compute nodes<!-- END GENERATED: rule:container-outside-slurm:title_en -->) { #containers }

<!-- BEGIN GENERATED: rule:container-outside-slurm -->
컨테이너는 Slurm 잡 안에서 실행하세요. 잡 밖의 컨테이너는 **금지**이며, 발견하면 바로 자동 삭제합니다(볼륨은 남습니다). 관리자에게 알립니다.
<!-- END GENERATED: rule:container-outside-slurm -->

## <!-- BEGIN GENERATED: rule:membership-end:title -->소속 기간 종료<!-- END GENERATED: rule:membership-end:title --> (<!-- BEGIN GENERATED: rule:membership-end:title_en -->Membership end<!-- END GENERATED: rule:membership-end:title_en -->) { #leave }

계정에 종료일이 정해져 있으면 로그인은 종료일의 <!-- BEGIN GENERATED: policy:leave_grace_days -->60<!-- END GENERATED: policy:leave_grace_days -->일 뒤부터 막히니, 그 전에 파일을 옮겨 주세요.
