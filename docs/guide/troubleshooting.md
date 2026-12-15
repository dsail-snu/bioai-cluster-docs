# 자주 묻는 질문과 문제 해결

자주 막히는 상황과 해결법입니다. 증상으로 찾아보세요.

## 접속

### 접속이 갑자기 안 되고 비밀번호도 안 먹어요

비밀번호를 여러 번 틀리면 접속한 IP가 자동으로 차단됩니다.

- **해결**: 관리자에게 차단 해제를 요청해 주세요. 접속하려던 IP 주소와 시각을 함께 적어 주세요. -> [도움 받기](../help.md)
- **예방**: SSH 키를 등록해서 비밀번호 없이 접속하세요. -> [접속하기](../start/connect.md)

### 접속이 잠깐 거부됐다가 풀려요

짧은 시간에 새 SSH 접속을 너무 많이 열었을 수 있습니다. -> [SSH 접속 빈도](../policy/rules.md#ssh-rate)
`~/.ssh/config`에 `ControlMaster`를 넣어 접속을 다시 쓰세요. -> [접속하기](../start/connect.md)

### 컴퓨팅 노드에 `ssh`했더니 거부돼요

컴퓨팅 노드는 **그 노드에서 내 잡이 실행 중일 때만** 들어갈 수 있습니다. `squeue --me`로 잡이 실행 중인 노드를 확인하고
그 노드로 접속하세요. -> [컴퓨팅 노드 접속](../start/connect.md#compute-nodes)
클러스터 안에서는 키가 필요 없으니, `~/.ssh/config`에 넣어 둔 `IdentityFile`이나 `-i` 옵션은 빼도 됩니다.

### 로그인 노드가 느리거나 내 프로세스가 죽어요

<!-- BEGIN GENERATED: login:limits -->로그인 노드에서는 한 사람이 CPU 16개, 메모리 32 GiB, 프로세스 4,096개까지 쓸 수 있습니다.<!-- END GENERATED: login:limits --> 무거운 작업이 이 한도에 걸린 것이니,
**계산은 `sbatch`로 컴퓨팅 노드에 제출**하세요. 지금 얼마나 쓰고 있는지는 `usage login-node`로 봅니다.
-> [첫 잡 제출하기](../start/first-job.md)

## 잡이 실행되지 않고 대기할 때 { #pending }

`squeue --me`의 `NODELIST(REASON)` 열이나 `sq`에 대기 사유가 나옵니다. `sq -W`는 대기 사유를 종류별로 묶어 보여 줍니다.

| 사유 | 뜻 | 대처 |
|------|-----|------|
| `Resources` | 요청한 만큼의 자원이 아직 비지 않음 | 기다리기. `--time`을 줄이면 빈틈에 먼저 들어갈 수 있음 |
| `Priority` | 우선순위가 더 높은 잡이 앞에 있음 | 기다리기. `--time`을 실제에 가깝게 줄이면 더 빨리 시작될 수 있음 |
| `QOSMaxLicensePerUser` | `high`나 `steinegger` 잡이 이미 하나 돌고 있음 (한 사람에 하나) | 앞의 잡이 끝나면 시작됨. 급하지 않으면 `--qos`를 빼고 `low`로 내기 |
| `AssocMaxJobsLimit` | 그 계정으로 동시에 실행할 수 있는 내 잡 수에 도달 | 내 다른 잡이 끝나면 시작됨. 한도는 `sacctmgr show assoc user=$USER format=Account,MaxJobs` |
| `QOSMaxCpuPerUserLimit` 등 `QOSMax*PerUser` | 그 QoS로 한 사람이 동시에 쓸 수 있는 자원에 도달 | 내 잡이 끝나면 시작됨. `qos`로 한도와 사용량 확인 |
| `QOSMax*PerJob`, `QOSMin*` | 잡 하나의 요청이 QoS의 한도를 넘거나 모자람 | 요청을 고치기 전에는 시작되지 않음. 취소하고 다시 제출 |
| `ReqNodeNotAvail`, `Reserved for maintenance` | 점검 중이거나 점검 예약이 잡혀 있어 노드를 쓸 수 없음. 점검 시작 전에 끝나지 않을 `--time`의 잡도 기다립니다 | 점검이 끝나면 시작됨. `scontrol show res`로 점검 시각 확인 |
| `Dependency` | 선행 잡(`--dependency`)을 기다리는 중 | 선행 잡 상태 확인 |
| `DependencyNeverSatisfied` | 선행 잡이 조건을 만족하지 못하고 끝남 | 잡을 취소하고 다시 제출 |
| `BeginTime` | `--begin`으로 정한 시각을 기다리는 중 | 정상. 그 시각에 시작됨 |
| `JobHeldUser` | 본인이 잡을 보류함 (`scontrol hold`) | `scontrol release <JOBID>` |
| `JobHeldAdmin` | 관리자가 잡을 보류함 | 관리자에게 문의 |
| `JobArrayTaskLimit` | 배열 잡의 `%N`으로 정한 동시 실행 수에 도달 | 정상. 앞의 태스크가 끝나면 시작됨 |
| `QOSNotAllowed` | 그 파티션이 받지 않는 QoS를 적음 | 취소하고 `--qos`를 빼고 다시 제출 |
| `PartitionConfig` | 요청이 파티션의 설정과 맞지 않음 | `scontrol show job <JOBID>`로 요청을 확인하고 고쳐서 다시 제출 |

대기 중이라고 같은 잡을 취소하고 다시 내거나 여러 번 내지 마세요. 순서가 뒤로 밀리고 제출 잡 수만 늘어납니다.

진단:

```bash
squeue --me --start                                      # 예상 시작 시각 (추정)
scontrol show job <JOBID> | grep -iE 'Reason|JobState|TRES'
sprio -j <JOBID> -l                                      # 우선순위 구성
qos                                                      # 내 QoS 한도와 사용량
```

QoS와 우선순위의 배경은 [Slurm 레퍼런스](../reference/slurm.md#qos)를 보세요.

## 제출이 거부될 때

제출할 때 거부되면 이유가 화면에 바로 나옵니다. 새 잡을 낼 수 있는지와 그 이유는 `usage submit`으로도 봅니다.

### 대화형 잡이 거부돼요 { #interactive }

`salloc`이나 로그인 노드에서 바로 실행한 `srun`이 거부될 때입니다. 이 클러스터에서는 대화형 잡을 쓰지 않습니다. 같은 명령을 배치 스크립트에 넣어 `sbatch`로 내세요. 디버깅도 짧은 배치 잡으로
하고, 출력은 `--output` 파일에서 `tail -f`로 봅니다. -> [잡 제출 규칙](../policy/rules.md#jobs)

### GPU 수가 맞지 않는다고 거부돼요

GPU 파티션마다 받을 수 있는 GPU 수가 정해져 있습니다. 메시지에 그 파티션이 받는 수가 나옵니다. -> [GPU 잡](../start/first-job.md#gpu)

<!-- BEGIN GENERATED: submit:refusals -->
### `Job violates accounting/QOS policy`

대기 중인 잡과 실행 중인 잡을 합쳐 한 사람이 **200개**까지 제출해 둘 수 있습니다. 배열 잡은 작업 하나하나를 셉니다. 앞의 잡이 끝나거나 필요 없는 잡을 취소하면 다시 제출할 수 있습니다. 내 잡 수는 `squeue --me -h -r | wc -l`로 봅니다.

### `Your membership ended on`

계정 종료일이 지나 새 잡을 낼 수 없습니다. 실행 중인 잡은 계속 실행되고, 로그인은 메시지에 적힌 날까지 남아 있으니 그 전에 파일을 옮겨 주세요. 종료일이 잘못되었다면 관리자에게 알려 주세요.

### `Your disk use on`

메시지에 적힌 곳에서 용량이나 파일 수가 한도에 도달해, 공간을 비울 때까지 새 잡을 낼 수 없습니다. 그곳에는 쓰기도 실패합니다. `usage storage`로 어디에 얼마나 쓰는지와 정리 후보 폴더를 보고 공간을 비우면, 곧 다시 제출할 수 있습니다. 실행 중인 잡은 계속 실행됩니다.
<!-- END GENERATED: submit:refusals -->

### `Requested node configuration is not available`

노드 하나가 가진 것보다 많은 자원을 요청했습니다. 예: 노드의 CPU나 메모리보다 많이, 또는 GPU 노드에서 CPU만 쓰는 잡에
남은 CPU보다 많이. 노드별 자원은 `sq` 또는 `sinfo -N -l`로 확인하세요. -> [GPU 노드에서 CPU만 쓰는 잡](../start/first-job.md#cpu-on-gpu)

### `Invalid account or account/partition combination specified`

쓸 수 없는 계정을 적었습니다. `--account`는 적지 않아도 됩니다. 클러스터가 `cpu`나 `gpu`로 정합니다. 내 계정은
`sacctmgr show assoc user=$USER format=Account,QOS%40`로 봅니다.

### `Invalid qos specification`

쓸 수 없는 QoS를 지정했거나, 그 파티션이 받지 않는 QoS입니다(예: `h200`에 `high`, `cpu`에 `low`). `qos`로 내가 쓸 수 있는
QoS를, [QoS](../reference/slurm.md#qos) 표로 파티션마다 받는 QoS를 확인하세요. 보통은 `--qos`를 적지 않아도 됩니다.

### `Job violates accounting/QOS policy`

잡 하나의 요청이 QoS의 한도를 넘습니다. 예: `--qos=short`에 하루보다 긴 `--time`, 한 사람의 CPU 한도보다 많은 CPU.
`--qos`를 빼고 내면 `--time`에 맞는 QoS가 정해집니다.

### 메모리나 CPU 옵션이 거절되거나 무시돼요

- `--mem`, `--mem-per-cpu`, `--mem-per-gpu`는 적을 수 없습니다. 메모리는 CPU 하나(GPU 잡은 GPU 하나)에 정해진 만큼 붙습니다.
  CPU 잡에서 메모리가 더 필요하면 CPU를 더 요청하세요.
- GPU 잡의 `--cpus-per-task`, `--cpus-per-gpu`, `--exclusive`는 무시되고, 화면에 알림이 나옵니다.

## 실행 중 문제

### 코드나 컨테이너에서 GPU가 안 보여요 { #no-gpu }

`torch.cuda.is_available()`가 `False`일 때 확인할 것입니다.

- GPU를 요청했는지 확인하세요(`--gres=gpu:h100:4`). GPU를 요청하지 않으면 0개입니다.
- 잡 안에서 `echo $CUDA_VISIBLE_DEVICES`, `nvidia-smi`로 할당된 GPU를 확인하세요.
- 로그인 노드에는 GPU가 없습니다. 잡 안에서 확인하세요.
- pip 휠의 CUDA 버전과 드라이버가 맞는지 확인하세요. 애매하면 CUDA가 들어 있는 컨테이너를 쓰세요. -> [컨테이너](containers.md)

### 잡이 메모리 부족으로 죽어요 { #oom }

잡은 할당받은 메모리까지만 쓸 수 있습니다. 넘으면 `oom-kill`로 끝납니다.

- 실제 사용량 확인: 끝난 잡은 `sacct -j <JOBID> --format=JobID,MaxRSS,ReqMem,State`,
  실행 중인 잡은 `sstat -j <JOBID> --format=MaxRSS`.
- 모자라면 CPU를 더 요청하세요(CPU 잡). 메모리는 CPU 수에 맞춰 붙습니다. GPU 잡은 GPU 수에 맞춰 붙습니다.
- CPU 노드에서 잡의 `/tmp`에 쓴 파일도 잡의 메모리로 셉니다. 큰 임시 파일은 `/data`에 두세요. -> [스토리지](storage.md)

### 잡이 갑자기 다시 큐로 돌아갔어요 { #requeue }

잡의 상태가 `REQUEUE`가 되었다면, 단계가 더 높은 QoS의 잡에 **선점**됐습니다(예: `low` 잡이 `high` 잡에, `long` 잡이 `short` 잡에).

```bash
sacct -D -j <JOBID> --format=JobID,Partition,State,Reason,Elapsed   # PREEMPTED 이면 선점 (-D: 다시 큐에 들어가기 전 기록까지)
```

- <!-- BEGIN GENERATED: slurm:preempt_signal:now -->잡에 곧바로 `--signal`로 정한 신호가 옵니다. 정하지 않았으면 모든 프로세스에 **SIGTERM**이 옵니다.<!-- END GENERATED: slurm:preempt_signal:now -->
  `trap`으로 받아 체크포인트를 남기세요. -> [선점](../reference/slurm.md#preemption), [체크포인트와 재시작](job-recipes.md#checkpoint)
- 밀리면 안 되는 GPU 잡은 `--qos=high`로 내세요(한 사람에 하나). CPU 잡은 `--time`이 짧을수록 높은 단계입니다. -> [QoS](../reference/slurm.md#qos)

### 잡이 갑자기 취소됐어요

- [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](../policy/rules.md#gpu-idle) 규칙으로 취소됐을 수 있습니다. `usage gpu <JOBID>`로 그 잡의
  GPU 사용률을 볼 수 있습니다.
- 실행 시간 한도(`--time`)에 도달하면 `TIMEOUT`으로 끝납니다. `sacct -j <JOBID>`의 `State`를 확인하세요.

### 프로그램이 비정상 종료됐을 때 코어 덤프

모든 노드에서 비정상 종료된 프로세스는 systemd-coredump가 받습니다. 코어 파일은 그 프로세스의 코어 크기 한도(`ulimit -c`)가
허용할 때만 저장되고, 기본 한도는 0이라 저장되지 않습니다. 잡에서 코어 파일을 남기려면 잡 스크립트 안에서
`ulimit -c unlimited`를 실행합니다. 내 코어 파일은 그 노드에서 `coredumpctl list`로 보고, 가장 최근 것을
`coredumpctl dump -o core`로 꺼냅니다. 컴퓨팅 노드의 것은 그 노드에서 내 잡이 실행 중일 때 접속해서 봅니다.

### `module: command not found`, 또는 원하는 CUDA 버전이 없어요

`module avail cuda`로 올라와 있는 버전을 확인하세요. 원하는 버전이 없으면 CUDA가 들어 있는 컨테이너를 쓰거나
관리자에게 요청하세요. -> [소프트웨어 모듈](modules.md)

### Ray가 `/tmp/ray` 권한 오류로 시작하지 않아요

Ray는 기본으로 노드의 `/tmp/ray`에 소켓과 로그를 둡니다. 잡마다 따로 쓰도록 스크립트 안에서 경로를 지정하세요.

```bash
export RAY_TMPDIR=/tmp/ray-$SLURM_JOB_ID      # ray.init(), ray start 가 이 아래를 씁니다
```

`/tmp` 아래의 짧은 경로를 쓰세요. Ray의 소켓 경로에는 길이 제한(107바이트)이 있어 `/home` 아래의 긴 경로는 실패할 수 있습니다.

### `/home`이나 `/data` 접근이 느려요

누군가 공유 스토리지에 큰 부하를 주고 있을 수 있습니다. 본인도 작은 파일이 많은 읽기와 쓰기는 잡의 `/tmp`에서 하세요.
-> [스토리지](storage.md#io)

## 자원

### 파티션은 어떻게 고르나요?

고르지 않아도 됩니다. CPU 잡은 `cpu`로, GPU 잡은 GPU 종류와 수에 맞는 파티션으로 갑니다. QoS도 CPU 잡은 `--time`으로,
GPU 잡은 기본 `low`로 정해집니다. -> [파티션](../reference/slurm.md#partitions), [QoS](../reference/slurm.md#qos)

### 내가 자원을 얼마나 썼는지 보고 싶어요

```bash
sshare -U                                                            # 내 fairshare
sreport cluster AccountUtilizationByUser start=<시작 날짜> -t hours   # 기간별 사용량
```

## AI 에이전트로 잡 제출이나 SSH를 해도 되나요?

쓸 수 있습니다. 다만 그 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)(접속 재시도 제한, 제출 전 현황 확인,
잡 제출 규칙 등)을 반드시 넣어야 합니다. 에이전트가 한 일의 책임은 그 에이전트를 실행한 사용자에게 있습니다.

## 그래도 안 되면

1. `scontrol show job <JOBID>`, `sacct -j <JOBID>` 출력을 확인하고,
2. 무엇을 시도했는지와 함께 문의하세요. -> [도움 받기](../help.md)

막연히 "안 돼요"보다 **잡 ID, 오류 메시지, 실행한 명령**을 함께 알려 주면 훨씬 빨리 해결됩니다.
