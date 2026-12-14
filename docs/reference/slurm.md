# Slurm 레퍼런스

[Slurm 기초](../start/slurm-basics.md)를 넘어, 클러스터가 잡을 **어떻게 배정하고, 줄 세우고, 선점하는지** 정리한 참고 문서입니다.
한도처럼 바뀔 수 있는 값은 문서 대신 아래 명령으로 **직접 확인**하세요.

## 명령어 전체

| 명령 | 용도 |
|---|---|
| `sbatch` | 배치 스크립트 제출 |
| `srun` | 잡 스크립트 안에서 명령(step) 실행 |
| `squeue` | 대기, 실행 중인 잡 조회 |
| `scancel` | 잡 취소 |
| `sinfo` | 노드, 파티션 상태 |
| `scontrol` | 잡, 노드, 파티션 상세 조회 (`show job`, `show node`, `show partition`) |
| `sacct` | **끝난 잡을 포함한** 이력 조회 |
| `sstat` | 실행 중인 잡의 실시간 자원 사용량 |
| `sprio` | 대기 중인 잡의 우선순위 구성 |
| `sshare` | Fairshare 점수 조회 |
| `sacctmgr` | 계정, 사용자, QoS, association 조회 |
| `sreport` | 기간별 사용량 리포트 |

클러스터가 따로 배포하는 명령도 있습니다.

<!-- BEGIN GENERATED: commands:table -->
| 명령 | 내용 |
|---|---|
| `qos` | 잡 제출에 쓸 수 있는 내 QoS |
| `sq` | 큐, 사용자별 사용 자원, 파티션별 남은 자원 |
| `usage` | 규칙별 내 현황 (경고, 한도, 취소) |
| `usage gpu` | 잡의 실제 GPU 사용: 사용률, SM 활동, 메모리, 전력 (실행 중이거나 끝난 잡) |
| `usage storage` | 내 용량과 파일 수, 경고 수준과 한도, 정리 후보 폴더, 정리 예정 /scratch 파일 |
| `usage io` | 공유 스토리지 I/O 점유율, 내 잡과 로그인 노드 세션의 I/O, 알림 여부 |
| `usage submit` | 새 잡 거부 여부와 이유: 제출 잡 한도, 제출 보류 |
| `usage login-node` | 이 로그인 노드의 내 CPU, 메모리, 프로세스 수와 사용자별 자원 한도 |
<!-- END GENERATED: commands:table -->

옵션은 각 명령의 `--help`가 항상 최신입니다.

### 클러스터 명령의 옵션

클러스터 명령마다의 옵션입니다. 명령의 정의에서 만들어지므로 `--help`와 같습니다.

<!-- BEGIN GENERATED: options:all -->
#### `qos`의 옵션

| 옵션 | 설명 |
|---|---|
| `-m`, `--me` | only the QoS you may submit against |
| `-a`, `--all` | include QoS held by no user (Slurm's built-in normal) |
| `-u`, `--user` `NAME` | answer for someone else instead of you |
| `--usage` | the live usage figures (--no-usage skips the job list) |
| `--json` | the model as JSON, for scripts (ignores $QOS_OPTIONS) |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `sq`의 옵션

| 옵션 | 설명 |
|---|---|
| `-m`, `--me` | only your jobs |
| `-u`, `--user` `USER` | only these users (comma list; * and ? match) |
| `-p`, `--partition` `PART` | only these partitions |
| `-w`, `--nodelist` `NODES` | only these nodes (a hostlist like gpu[1-3,8], or globs) |
| `-t`, `--states` `STATES`, `--state` `STATES` | only these job states (R,PD or running,pending; all includes finished) |
| `-j`, `--jobs` `IDS` | only these job IDs |
| `-A`, `--account` `ACCOUNTS` | only these accounts |
| `-q`, `--qos` `QOS` | only these QoS |
| `-n`, `--name` `NAMES` | only these job names |
| `--queue` `WHICH` | the job list: mine (a job filter shows what it selects), all, or none (기본: `all`) |
| `-a`, `--all` | everything: everyone's jobs (--queue all), USERS and every pool's nodes |
| `--no-queue` | no job list (--queue none) |
| `-U`, `--users` | who holds what (each GPU type under a high QoS and a low one), each user's share of the GPUs (기본: 끔) |
| `--teams` | with USERS, each user's team and each team's high QoS quota in use (기본: 끔) |
| `-W`, `--why` | why jobs wait: reason families, then Slurm's codes |
| `--resources` | the CPU / memory / GPU table |
| `-d`, `--detail` | full node states and reasons, and who is behind each pending reason |
| `--group` | pending jobs above running ones (--no-group: job ID order) |
| `--split` | break each pool into the partitions it is split across |
| `--cpu-nodes` | the nodes of pools without GPUs, not only their totals (기본: 끔) |
| `-P`, `--partitions` | pool totals only |
| `-N`, `--nodes`, `--show-nodes` | a flat node list, as in sinfo -N |
| `--gres` `NAME` | the generic resource to count (default: the one most nodes have) |
| `-i`, `--interval` `SEC`, `--iterate` `SEC` | redraw every SEC seconds (at least 2); while Slurm fails or does not answer, the wait doubles, up to 60s or SEC if longer |
| `--json` | the model as JSON, for scripts (ignores $SQ_OPTIONS) |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's figures instead of yours |
| `--json` | one object, schema 1 (below) |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage gpu`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's jobs instead of yours |
| `--source` `WHERE` | auto (default: Slurm's figures where the job has them, else Prometheus'), slurm or prometheus |
| `--json` | one object, schema 1 (below): jobs, one report each; skipped, jobs not in the accounting yet |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage storage`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's figures instead of yours |
| `--top` `N` | rows per table of folders and scratch files (default 10) |
| `--json` | one object, schema 1 (below): space, folders, sizes, scans, scratch |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage io`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's figures instead of yours |
| `--hours` `N` | the I/O window, in hours (default 24) |
| `--top` `N` | rows per table (default 10) |
| `--json` | one object, schema 1 (below): jobs, logins, nodes, disks |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage submit`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's figures instead of yours |
| `--json` | one object, schema 1 (below) |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |

#### `usage login-node`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's figures instead of yours |
| `--json` | one object, schema 1 (below) |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |
<!-- END GENERATED: options:all -->

## 파티션 { #partitions }

<!-- BEGIN GENERATED: partitions:table -->
| 파티션 | 최대 실행 시간 | 노드 | 노드당 GPU | 우선순위 단계 | 밀려날 수 있음 |
|---|---|---|---|---|---|
| `cpu-short` | 하루 | 20대 | - | 300 | 아니요 |
| `cpu-standard` (기본) | 7일 | 20대 | - | 200 | 예 |
| `cpu-long` | 30일 | 20대 | - | 100 | 예 |
| `cpu-farm` | 7일 | 20대 | - | 10 | 예 |
| `gpu-8farm` | 하루 | 2대 | 8개만 | 300 | 아니요 |
| `gpu-8farm-bf` | 하루 | 2대 | 8개만 | 100 | 예 |
| `gpu-4farm` | 하루 | 5대 | 4개만 | 300 | 아니요 |
| `gpu-4farm-bf` | 하루 | 5대 | 4개만 | 100 | 예 |
| `gpu-h200` | 하루 | 1대 | 최대 8개 | 500 | 아니요 |
<!-- END GENERATED: partitions:table -->

- CPU 잡은 `--partition`을 적지 않으면 기본 파티션으로 갑니다.
- GPU 파티션은 `--account=gpu`로만 받습니다. 표에서 노드당 GPU가 "4개만"처럼 적힌 파티션은 노드마다 그 수로만 받습니다. -> [GPU 잡](../start/first-job.md#gpu)
- 일부 파티션은 정해진 QoS로만 받습니다. 내가 쓸 수 있는 QoS와 그 한도는 `qos`로 봅니다. -> [QoS](#qos)
- 같은 노드를 쓰는 파티션이 여럿이면 우선순위 단계가 높은 파티션의 잡이 먼저 시작되고, 낮은 단계의 잡을 밀어낼 수
  있습니다. -> [선점](#preemption)
- 파티션의 지금 설정은 `scontrol show partition <이름>`으로 봅니다.

## QoS { #qos }

QoS(Quality of Service)는 잡의 **우선순위와 한도**를 정하는 등급입니다. 이 클러스터에서는 파티션마다 QoS가 붙어 있어서,
보통은 `--qos`를 적지 않아도 됩니다. 한 사람이 그 파티션에서 동시에 쓸 수 있는 CPU 수 같은 한도가 여기에 걸려 있습니다.

```bash
qos                  # 내가 쓸 수 있는 QoS, 우선순위, 한도, 지금 쓰고 있는 양
qos --help           # 전체 옵션 (항상 최신)
```

원본 데이터를 직접 보려면:

```bash
sacctmgr show assoc user=$USER format=Account,User,QOS%50,MaxJobs,MaxSubmit
sacctmgr show qos format=Name,Priority,MaxWall,MaxTRESPU%30,MaxTRESPerJob%30,MaxSubmitPU
```

- `MaxJobs`는 그 계정으로 **동시에 실행할 수 있는** 내 잡 수입니다. 넘는 잡은 `AssocMaxJobsLimit`으로 기다립니다.
- `MaxSubmitPU`, `MaxSubmit`은 **제출해 둘 수 있는** 잡 수입니다. 넘는 잡은 제출할 때 거부됩니다. 내 현황은 `usage submit`으로 봅니다.

## 우선순위 { #priority }

대기 중인 잡의 순서는 여러 요소를 합친 **우선순위 점수**(multifactor)로 정해집니다.

| 요소 | 의미 |
|---|---|
| **파티션의 우선순위 단계** | 같은 노드를 두고 다투면 단계가 높은 파티션의 잡이 먼저입니다 |
| **QoS** | QoS마다 우선순위가 있습니다 |
| **Fairshare** | 최근에 적게 쓴 사람을 우대. 많이 쓸수록 점수가 내려가고, 시간이 지나면 서서히 회복됩니다 |
| **기다린 시간** | 오래 기다린 잡일수록 조금씩 올라갑니다 |

요소별 가중치와 회복 속도(반감기)는 클러스터 설정입니다. 확인하려면:

```bash
scontrol show config | grep -i '^Priority'
```

### Backfill { #backfill }

스케줄러는 **Backfill** 방식입니다. 앞에 선 잡이 자원을 기다리는 동안, 그 잡의 시작을 늦추지 않는 작은 잡이나 짧은 잡을
먼저 실행합니다. **`--time`을 현실적으로 짧게 적으면 backfill로 더 빨리 시작**될 수 있습니다.

### 내 위치 확인

```bash
sprio -j <JOBID> -l      # 대기 중인 잡 하나의 우선순위 구성
sprio -l                 # 대기 중인 잡 전체
sshare -U                # 내 fairshare 점수
```

## 선점 { #preemption }

### 누가 누구를 선점하나

- 같은 노드를 쓰는 파티션끼리, **우선순위 단계가 높은 파티션의 잡이 낮은 파티션의 잡을 밀어냅니다.**
- 이름 끝이 `-bf`인 GPU 파티션은 같은 노드의 다른 GPU 파티션보다 단계가 낮습니다. 비어 있으면 바로 시작하지만 밀려날 수 있습니다.
- 어느 파티션이 밀려날 수 있는지는 [파티션](#partitions) 표에 있습니다.

### 선점되면 일어나는 일

1. <!-- BEGIN GENERATED: slurm:preempt_signal:now -->잡에 곧바로 `--signal`로 정한 신호가 옵니다. 정하지 않았으면 모든 프로세스에 **SIGTERM**이 옵니다.<!-- END GENERATED: slurm:preempt_signal:now --> 막 시작한 잡도 선점될 수 있습니다.
2. 그래도 끝나지 않은 프로세스는 선점부터 <!-- BEGIN GENERATED: slurm:sigkill_after_seconds -->120<!-- END GENERATED: slurm:sigkill_after_seconds -->초 뒤 **SIGKILL**로 종료됩니다.
3. 배치 잡은 **requeue**됩니다. 큐로 돌아가 다시 실행되고, 체크포인트가 있으면 거기서 이어 갑니다.

<!-- BEGIN GENERATED: slurm:preempt_signal:signal -->`--signal`로 정한 신호는 시간 만료가 다가올 때와 선점될 때 모두 옵니다. 선점 때는 `SIGTERM` 대신 그 신호가 곧바로 옵니다.<!-- END GENERATED: slurm:preempt_signal:signal -->
신호를 `trap`으로 받아 체크포인트를 남기세요. 트랩은 마지막 순간을 쓰는 수단일 뿐입니다. **체크포인트를 주기적으로
남기고, 재시작하면 이어서 실행되도록** 짜는 것이 근본 대책입니다. -> [체크포인트와 재시작](../guide/job-recipes.md#checkpoint)

!!! tip "갑자기 `PD`로 돌아간 잡"
    실행 중이던 잡이 갑자기 `PD`(pending)로 돌아갔다면 선점됐을 수 있습니다.
    `sacct -D -j <JOBID> --format=JobID,State,Reason,Elapsed`로 확인하면 `PREEMPTED` 뒤에 같은 JobID로 새 시도가 붙어 있습니다.
    `-D`(`--duplicates`)가 없으면 `sacct`는 가장 최근 시도만 보여 줍니다.

## GPU 잡의 자원 { #gpu }

- GPU 파티션마다 노드당 받을 수 있는 GPU 수가 정해져 있습니다. 다른 수는 제출할 때 거부되고, 메시지에 그 파티션이 받는 수가 나옵니다.

<!-- BEGIN GENERATED: policy:gpus_by_partition -->
- `gpu-4farm`: 4
- `gpu-4farm-bf`: 4
- `gpu-8farm`: 8
- `gpu-8farm-bf`: 8
<!-- END GENERATED: policy:gpus_by_partition -->

- GPU 하나에 CPU와 메모리가 기본으로 붙습니다. CPU를 더 쓰려면 `--cpus-per-task`로 적되, GPU 하나에 최대
  <!-- BEGIN GENERATED: policy:max_cpus_per_gpu -->26<!-- END GENERATED: policy:max_cpus_per_gpu -->개입니다.
- `--cpus-per-gpu`는 이 클러스터에서 코어 단위로 셉니다. 1을 적으면 CPU 2개(코어 하나의 스레드 둘)입니다.
- GPU 노드에서 CPU만 쓰는 잡은 GPU 몫으로 묶이지 않은 몇 개의 CPU만 쓸 수 있습니다. -> [GPU 노드에서 CPU만 쓰는 잡](../start/first-job.md)

실제로 받은 양은 이렇게 확인합니다.

```bash
scontrol show job <JOBID> | grep -i tres
```

### 자원 격리

잡마다 CPU, GPU, 메모리가 cgroup으로 격리됩니다.

- 다른 잡의 GPU는 **보이지 않습니다**. `nvidia-smi`에는 내게 할당된 GPU만 나옵니다.
- 메모리 한도를 넘으면 그 잡만 OOM으로 종료됩니다. 노드 전체는 안전합니다.
- 한 노드에서 내 마지막 잡이 끝나면 그 노드에 남은 내 프로세스와 임시 파일(`/tmp`, `/dev/shm`)이 정리됩니다.

## 사용량 조회

```bash
# 끝난 잡 상세 (실패 원인 추적에 유용)
sacct -j <JOBID> --format=JobID,JobName,Partition,State,ExitCode,Elapsed,AllocTRES%50,MaxRSS,Reason

# 기간 지정
sacct -S <YYYY-MM-DD> -E now -X --format=JobID,JobName,State,Elapsed,AllocTRES%40

# 실행 중인 잡의 실시간 사용량 (메모리, CPU)
sstat -j <JOBID> --format=JobID,MaxRSS,AveCPU,NTasks

# 기간별 사용량
sreport cluster AccountUtilizationByUser start=<YYYY-MM-DD> -t hours
```

## 자주 쓰는 옵션 { #options }

```text
# 자원
--partition=NAME                 파티션 (CPU 잡은 생략하면 기본)
--account=gpu                    GPU 잡의 계정
--gpus-per-node=N                노드당 GPU 수 (파티션마다 정해진 수)
--cpus-per-task=N                태스크당 CPU
--mem=NG / --mem-per-cpu=NG      메모리 (생략하면 CPU 수에 맞춰)
--nodes=N                        노드 수
--ntasks=N / --ntasks-per-node=N 태스크 분배

# 메타, 스케줄
--job-name=NAME                  잡 이름
--time=D-HH:MM:SS                최대 실행 시간 (짧게 적을수록 backfill에 유리)
--dependency=afterok:JOBID       선행 잡이 성공한 뒤 시작
--array=A-B%C                    배열 잡 (동시 C개)
--requeue                        선점되거나 노드 장애 시 다시 큐로
--signal=B:USR1@120              시간 제한 전에 신호 받기

# 입출력, 실행
--output=PATTERN --error=PATTERN %x 잡 이름, %j 잡 ID, %N 노드, %a 배열 인덱스
--chdir=DIR                      작업 디렉터리
--export=ALL|NONE|VAR=<값>        환경 변수 전달

# 컨테이너 (잡 안의 srun에)
--container-image=  --container-mounts=  --container-workdir=
```

<!-- BEGIN GENERATED: service:job_notices -->잡에 `--mail-type`을 적어도 알림은 보내지 않습니다.<!-- END GENERATED: service:job_notices -->

`--time`이 파티션 상한보다 길면 제출할 때 거부됩니다. 상한은 [파티션](#partitions) 표와 `scontrol show partition`으로 확인하세요.
컨테이너 옵션은 [컨테이너](../guide/containers.md)를 보세요.

전체 옵션은 `man sbatch`, `man srun`, 또는 [Slurm 공식 문서](https://slurm.schedmd.com/sbatch.html)를 참고하세요.

## 환경 변수

잡 안에서 쓸 수 있는 주요 변수입니다.

| 변수 | 의미 |
|---|---|
| `SLURM_JOB_ID` | 잡 ID |
| `SLURM_JOB_NODELIST` | 할당된 노드 목록 |
| `SLURM_JOB_NUM_NODES` | 노드 수 |
| `SLURM_NTASKS` | 태스크 수 |
| `SLURM_CPUS_PER_TASK` | 태스크당 CPU |
| `SLURM_GPUS_ON_NODE` | 이 노드에서 할당된 GPU 수 |
| `CUDA_VISIBLE_DEVICES` | 내게 보이는 GPU 인덱스 (cgroup으로 격리됨) |
| `SLURM_ARRAY_TASK_ID` / `SLURM_ARRAY_JOB_ID` | 배열 잡 인덱스, ID |
| `SLURM_PROCID` / `SLURM_LOCALID` | 분산 실행 시 전역, 로컬 랭크 |
| `SLURM_SUBMIT_DIR` | 제출한 디렉터리 |
| `SLURM_RESTART_COUNT` | 다시 큐에 들어가 실행된 횟수 |

## 더 읽기

- 컨테이너 -> [컨테이너](../guide/containers.md)
- 모듈, CUDA -> [소프트웨어 모듈](../guide/modules.md)
- 문제 해결 -> [자주 묻는 질문과 문제 해결](../guide/troubleshooting.md)
