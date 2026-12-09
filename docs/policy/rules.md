# 사용 규정

GPU는 모두가 함께 쓰는 자원입니다. 아래 규칙은 모든 사용자와 AI 에이전트에 똑같이 적용되며, 예외는 없습니다.

## 잡 제출 규칙 { #jobs }

--8<-- "job-rules.md"

### <!-- BEGIN GENERATED: rule:queued-jobs:title -->제출 잡 한도<!-- END GENERATED: rule:queued-jobs:title --> { #submit }

<!-- BEGIN GENERATED: rule:queued-jobs -->
한 사람이 제출해 둘 수 있는 잡 수에 따로 한도는 없습니다.
<!-- END GENERATED: rule:queued-jobs -->
내 잡 수는 <!-- BEGIN GENERATED: rule:queued-jobs:check -->`usage submit`<!-- END GENERATED: rule:queued-jobs:check -->으로 봅니다.

## GPU 사용

### <!-- BEGIN GENERATED: rule:gpu-idle:title -->GPU 유휴 잡<!-- END GENERATED: rule:gpu-idle:title --> { #gpu-idle }

--8<-- "gpu-idle.md"

<!-- BEGIN GENERATED: rule:gpu-idle:criterion -->GPU 사용률이 **1% 이하**이면 쓰지 않는 것으로 셉니다.<!-- END GENERATED: rule:gpu-idle:criterion --> 내 잡의 GPU 사용률은 <!-- BEGIN GENERATED: rule:gpu-idle:check -->`usage gpu`<!-- END GENERATED: rule:gpu-idle:check -->로 봅니다.

### <!-- BEGIN GENERATED: rule:gpu-outside-job:title -->Slurm 잡 밖 GPU 프로세스<!-- END GENERATED: rule:gpu-outside-job:title --> { #gpu-outside-job }

<!-- BEGIN GENERATED: rule:gpu-outside-job -->
Slurm 잡 밖에서 GPU를 쓰는 프로세스는 **금지**입니다. 15분 넘게 이어지면 본인과 관리자에게 알리고, 계속되면 1시간마다 다시 알려 드립니다.
<!-- END GENERATED: rule:gpu-outside-job -->

### 규정을 피하려는 행위 { #deception }

GPU를 쓰는 것처럼 보이게 하는 인위적인 연산이나 주기적 부하, 판정 기준 바로 아래로 맞춘 부하, 프로세스 이름 위장,
다른 사람 계정의 사용은 모두 규정을 피하려는 행위로 봅니다. 해당 잡은 바로 취소하고, 관리자 검토 뒤 이용을 영구히 제한합니다.
코드 오류로 GPU가 놀다가 취소된 잡은 제재 대상이 아닙니다.

## 접속

### <!-- BEGIN GENERATED: rule:ssh-rate:title -->SSH 접속 빈도<!-- END GENERATED: rule:ssh-rate:title --> { #ssh-rate }

<!-- BEGIN GENERATED: rule:ssh-rate -->
한 사람이 **10분 동안 새 SSH 접속을 100번** 넘게 열면 새 접속이 **10분 동안 차단**됩니다. 차단 중에 계속 시도하면 최대 60분까지 늘어납니다. 열려 있는 접속은 유지됩니다. 90번이 되면 메일로 미리 알려 드립니다.
<!-- END GENERATED: rule:ssh-rate -->

## 로그인 노드

### <!-- BEGIN GENERATED: rule:login-limits:title -->로그인 노드 한도<!-- END GENERATED: rule:login-limits:title --> { #login }

<!-- BEGIN GENERATED: login:limits -->
로그인 노드에는 사용자별 자원 한도가 따로 걸려 있지 않습니다.
<!-- END GENERATED: login:limits -->
학습 같은 무거운 계산은 로그인 노드에서 돌리지 않고 잡으로 내 주세요. 확인: <!-- BEGIN GENERATED: rule:login-limits:check -->`usage login-node`<!-- END GENERATED: rule:login-limits:check -->

## 스토리지

### <!-- BEGIN GENERATED: rule:disk:title -->스토리지 한도<!-- END GENERATED: rule:disk:title --> { #disk }

<!-- BEGIN GENERATED: quota:section -->
사람마다 정해진 스토리지 한도는 없습니다. 사용량은 `usage storage`로 보실 수 있습니다.
<!-- END GENERATED: quota:section -->

## 컨테이너

컨테이너 사용법은 [컨테이너](../guide/containers.md)에 있습니다.

### <!-- BEGIN GENERATED: rule:container-outside-slurm:title -->컴퓨팅 노드의 Slurm 잡 밖 컨테이너<!-- END GENERATED: rule:container-outside-slurm:title --> { #containers }

<!-- BEGIN GENERATED: rule:container-outside-slurm -->
컨테이너는 Slurm 잡 안에서 실행하세요. 잡 밖의 컨테이너는 **금지**이며, 본인과 관리자에게 알립니다.
<!-- END GENERATED: rule:container-outside-slurm -->

## <!-- BEGIN GENERATED: rule:membership-end:title -->소속 기간 종료<!-- END GENERATED: rule:membership-end:title --> { #leave }

계정에 종료일이 정해져 있으면 로그인은 종료일의 <!-- BEGIN GENERATED: policy:leave_grace_days -->60<!-- END GENERATED: policy:leave_grace_days -->일 뒤부터 막히니, 그 전에 파일을 옮겨 주세요.
