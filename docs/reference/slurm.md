# Slurm 레퍼런스

[Slurm 기초](../start/slurm-basics.md)를 넘어, 클러스터가 잡을 **어떻게 배정하고, 줄 세우고, 선점하는지** 정리한 참고 문서입니다.
한도처럼 바뀔 수 있는 값은 문서 대신 아래 명령으로 **직접 확인**하세요.

## 클러스터 구성 { #hardware }

| 항목 | 내용 | 확인 명령 |
|---|---|---|
| 운영체제 | Rocky Linux 9.7, 로그인 노드와 컴퓨팅 노드 모두 | `cat /etc/os-release` |
| 스케줄러 | Slurm 26.05 | `sinfo --version` |
| 공유 파일시스템 | IBM Storage Scale, 곧 GPFS. `/home`, `/data`, 공용 소프트웨어 | `df -h /home /data` |
| 환경 모듈 | Lmod 9.5와 OpenHPC 소프트웨어 | `module --version` |

<!-- BEGIN GENERATED: partitions:hardware -->
| 파티션 | 노드 | 노드마다 CPU | 노드마다 메모리 | 노드마다 GPU |
|---|---|---|---|---|
| `cpu` | 20대 | 112개 | 503 GiB | - |
| `h100x8` | 2대 | 224개 | 2,015 GiB | H100 8장 |
| `h100x4` | 5대 | 224개 | 2,015 GiB | H100 8장 |
| `h200` | 1대 | 224개 | 2,015 GiB | H200 8장 |
<!-- END GENERATED: partitions:hardware -->

- GPU 메모리는 H100 한 장에 80 GB, H200 한 장에 141 GB입니다. 잡 안에서 `nvidia-smi`로 확인할 수 있습니다.
- `h100x4` 노드에도 GPU가 8장 있습니다. 노드마다 GPU 4장 잡 두 개가 함께 돕니다.
- 노드마다 CPU 몇 개와 메모리 일부는 시스템 몫으로 남겨 두어서, 잡이 받을 수 있는 양은 표보다 조금 적습니다.
  지금 받을 수 있는 양은 `sq`가 보여 줍니다.

### CPU와 코어 { #cpus-and-cores }

Slurm이 세는 CPU는 **하드웨어 스레드**입니다. 물리 코어 하나에 스레드가 2개라서, 표의 CPU 112개는 물리 코어 56개입니다.
이 클러스터에서는 태스크 하나가 **물리 코어를 통째로** 받습니다. 그래서 CPU는 2개 단위로 할당되고, `--cpus-per-task=3`을
요청하면 4개를 받습니다. 프로그램의 스레드 수는 받은 CPU 수(`$SLURM_CPUS_PER_TASK`)에 맞추세요. -> [CPU 스레드 수와 빌드 병렬 수](../guide/job-recipes.md#cpu-스레드-수와-빌드-병렬-수)

## 명령어 전체

| 명령 | 용도 |
|---|---|
| `sbatch` | 배치 스크립트 제출 |
| `srun` | 잡 스크립트 안에서 명령 실행 |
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
| `usage storage` | 내 용량과 파일 수, 경고 수준과 한도, 정리 후보 폴더 |
| `usage io` | 공유 스토리지 I/O 점유율, 내 잡과 로그인 노드 세션의 I/O, 과다 점유 여부 |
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
| `-W`, `--why` | why jobs wait: reason families, then Slurm's codes and its words for each |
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
| `--top` `N` | rows per table of folders (default 10) |
| `--json` | one object, schema 1 (below): space, folders, sizes, scans |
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
| 파티션 | 최대 실행 시간 | 노드 | 노드당 GPU | 받는 QoS |
|---|---|---|---|---|
| `cpu` (기본) | 30일 | 20대 | - | `short`, `medium`, `long` |
| `h100x8` | 하루 | 2대 | 8개만 | `high`, `low` |
| `h100x4` | 하루 | 5대 | 4개만 | `high`, `low` |
| `h200` | 하루 | 1대 | 4, 8개만 | `steinegger`, `low` |
<!-- END GENERATED: partitions:table -->

- 파티션은 노드 묶음입니다. 보통은 적지 않아도 됩니다. CPU 잡은 `cpu`로, GPU 잡은 GPU 종류와 수에 맞는 파티션으로 갑니다.
- 표에서 노드당 GPU가 "4개만"처럼 적힌 파티션은 노드마다 그 수로만 받습니다. -> [GPU 잡](../start/first-job.md#gpu)
- 파티션마다 받는 QoS가 정해져 있습니다. -> [QoS](#qos)
- 파티션의 지금 설정은 `scontrol show partition <이름>`으로 봅니다.

## QoS { #qos }

QoS(Quality of Service)는 잡의 **우선순위 단계, 최대 실행 시간, 한 사람의 한도, 밀어내기**를 정합니다.
보통은 `--qos`를 적지 않아도 됩니다. 제출할 때 클러스터가 정해 줍니다.

<!-- BEGIN GENERATED: qos:table -->
| QoS | 파티션 | 단계 | 밀어내는 QoS | 최대 실행 시간 | 한 사람의 CPU | 한 사람이 한 번에 | 받는 잡 |
|---|---|---|---|---|---|---|---|
| `short` | `cpu` | 3 | `medium`, `long` | 하루 | 256개 | - | `--time`이 하루 이하인 CPU 잡 (`--time`을 적지 않은 잡 포함) |
| `medium` | `cpu` | 2 | `long` | 7일 | 512개 | - | `--time`이 7일 이하인 CPU 잡 |
| `long` | `cpu` | 1 | 없음 | 30일 | 1,024개 | - | `--time`이 그보다 긴 CPU 잡 |
| `low` | `h100x8`, `h100x4`, `h200` | 1 | 없음 | 하루 | - | - | GPU 파티션에서 `--qos`를 적지 않은 잡 |
| `high` | `h100x8`, `h100x4` | 2 | `low` | 하루 | - | `high`, `steinegger` 합쳐 1개 | `--qos=high`로 적은 잡 |
| `steinegger` | `h200` | 2 | 없음 | 하루 | - | `high`, `steinegger` 합쳐 1개 | 허락된 사람이 `--qos=steinegger`로 적은 잡 |
<!-- END GENERATED: qos:table -->

- **단계**가 높은 잡이 먼저 시작합니다. 같은 단계에서는 최근에 적게 쓴 사람의 잡이 먼저입니다. -> [우선순위](#priority)
- **밀어내기**: 자원이 모자라면 단계가 높은 잡이 밀어내는 QoS의 잡을 멈추고 그 자리에서 시작합니다. -> [선점](#preemption)
- **CPU는 짧을수록 높은 단계입니다.** 대신 한 사람이 한 번에 쓸 수 있는 CPU는 짧은 QoS일수록 적습니다.
- "한 사람이 한 번에"에 수가 적힌 QoS는 그만큼만 동시에 돌고, 나머지는 앞의 잡이 끝날 때까지 기다립니다.
  기다리는 이유는 `QOSMaxLicensePerUser`로 보입니다.
- `steinegger`는 `h200`에서 노드당 GPU 1, 2, 4, 8장을 받습니다. 최대 실행 시간은 다른 GPU 잡처럼 하루입니다.
- 한도를 처음부터 넘는 잡(예: `--qos=short --time=3-00:00:00`)은 기다리지 않고 제출할 때 거절됩니다.

한도와 지금 쓰고 있는 양은 `qos`로 봅니다.

```bash
qos                  # 내가 쓸 수 있는 QoS, 우선순위, 한도, 지금 쓰고 있는 양
qos --help           # 전체 옵션 (항상 최신)
```

원본 데이터를 직접 보려면:

```bash
sacctmgr show assoc user=$USER format=Account,User,QOS%50,MaxJobs,MaxSubmit
sacctmgr show qos format=Name,Priority,Preempt,MaxWall,MaxTRESPU%30,Flags%30
```

### 계정 { #accounts }

계정은 사용량을 묶어 세는 단위입니다. 모든 사람이 `cpu`와 `gpu` 두 계정을 갖고, 제출할 때 클러스터가 정합니다.
GPU를 요청한 잡은 `gpu`, 요청하지 않은 잡은 `cpu` 계정입니다(GPU 노드에서 CPU만 쓰는 잡도 `cpu`). `--account`는 적지 않아도 됩니다.

- `MaxSubmit`은 한 계정에 **제출해 둘 수 있는** 내 잡 수입니다(대기와 실행을 합쳐서). 넘는 잡은 제출할 때 거부됩니다.
  내 현황은 `usage submit`으로 봅니다.

## 우선순위 { #priority }

대기 중인 잡의 순서는 두 가지로 정해집니다.

| 요소 | 의미 |
|---|---|
| **QoS 단계** | 단계가 높은 QoS의 잡이 먼저입니다. 우선순위 점수의 만 단위가 단계입니다(3단계는 30000대) |
| **Fairshare** | 같은 단계 안에서 최근에 적게 쓴 사람이 먼저입니다(0~1000점). 많이 쓸수록 내려가고, 시간이 지나면 서서히 회복됩니다 |

- 기다린 시간, 잡 크기, 파티션은 순서에 들어가지 않습니다. 단계와 fairshare가 같으면 먼저 낸 잡이 먼저입니다.
- fairshare 점수는 단계 간격(10000)보다 훨씬 작아서, 단계를 넘지 않습니다.
- 사용량은 GPU 잡은 GPU로, CPU 잡은 CPU로 셉니다. GPU 1장은 CPU 24개와 같은 양입니다.

### Fairshare 예시 { #fairshare }

Fairshare는 "최근에 덜 쓴 사람에게 먼저 차례를 주는" 점수입니다. 지난 사용량은 시간이 지날수록 적게 셉니다.

- A와 B가 같은 시각에 `--gres=gpu:h100:4` 잡을 하나씩 냈습니다. 둘 다 `low`라서 QoS 단계는 같습니다.
- A는 지난 며칠 동안 GPU를 많이 썼고, B는 거의 쓰지 않았습니다. 그러면 B의 fairshare 점수가 더 높습니다.
- 노드가 비면 B의 잡이 먼저 시작합니다. A가 한동안 쓰지 않으면 A의 점수도 다시 올라갑니다.
- 단계가 다른 잡 사이에서는 fairshare가 순서를 바꾸지 못합니다. B의 `low` 잡은 A의 `high` 잡보다 먼저 시작하지 않습니다.

회복 속도(반감기) 같은 설정은 이렇게 확인합니다.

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

- 자원이 모자라면 **QoS 단계가 높은 잡이 그 QoS가 밀어내는 QoS의 잡을 밀어냅니다.** 표는 [QoS](#qos)에 있습니다.
- CPU에서는 `short`가 `medium`과 `long`을, `medium`이 `long`을 밀어냅니다.
- GPU에서는 `high`가 `low`를 밀어냅니다. `h200`에는 `high`가 없어서 `low` 잡도 밀려나지 않습니다.
- 밀려날 수 있는 잡(`medium`, `long`, `low`)은 체크포인트를 남기도록 짜 주세요.

### 선점되면 일어나는 일

1. <!-- BEGIN GENERATED: slurm:preempt_signal:now -->잡에 곧바로 `--signal`로 정한 신호가 옵니다. 정하지 않았으면 모든 프로세스에 **SIGTERM**이 옵니다.<!-- END GENERATED: slurm:preempt_signal:now --> 막 시작한 잡도 선점될 수 있습니다.
2. 그래도 끝나지 않은 프로세스는 선점부터 <!-- BEGIN GENERATED: slurm:sigkill_after_seconds -->240<!-- END GENERATED: slurm:sigkill_after_seconds -->초 뒤 **SIGKILL**로 종료됩니다.
3. 배치 잡은 **requeue**됩니다. 큐로 돌아가 다시 실행되고, 체크포인트가 있으면 거기서 이어 갑니다.

<!-- BEGIN GENERATED: slurm:preempt_signal:signal -->`--signal`로 정한 신호는 시간 만료가 다가올 때와 선점될 때 모두 옵니다. 선점 때는 `SIGTERM` 대신 그 신호가 곧바로 옵니다.<!-- END GENERATED: slurm:preempt_signal:signal -->
신호를 `trap`으로 받아 체크포인트를 남기세요. 트랩은 마지막 순간을 쓰는 수단일 뿐입니다. **체크포인트를 주기적으로
남기고, 재시작하면 이어서 실행되도록** 짜는 것이 근본 대책입니다. -> [체크포인트와 재시작](../guide/job-recipes.md#checkpoint)

!!! tip "갑자기 `PD`로 돌아간 잡"
    실행 중이던 잡이 갑자기 `PD`(pending)로 돌아갔다면 선점됐을 수 있습니다.
    `sacct -D -j <JOBID> --format=JobID,State,Reason,Elapsed`로 확인하면 `PREEMPTED` 뒤에 같은 JobID로 새 시도가 붙어 있습니다.
    `-D`(`--duplicates`)가 없으면 `sacct`는 가장 최근 시도만 보여 줍니다.

## GPU 잡의 자원 { #gpu }

GPU 잡은 **GPU 종류와 노드당 GPU 수만** 적습니다. 파티션, QoS, 계정, CPU, 메모리는 제출할 때 클러스터가 정합니다.
`--gres=gpu:h100:4`와 `--gpus-per-node=4`는 같은 요청입니다. 종류를 적지 않으면 `h100`입니다.

### 파티션마다 받는 GPU 수 { #gpu-counts }

<!-- BEGIN GENERATED: policy:gpus_by_partition -->
- `h100x4`: 4
- `h100x8`: 8
- `h200`: 4, 8
<!-- END GENERATED: policy:gpus_by_partition -->

- `h100x4`는 노드당 GPU 4장 잡과 CPU만 쓰는 잡을 받습니다.
- `h100x8`은 노드당 GPU 8장 잡과 CPU만 쓰는 잡을 받습니다.
- `h200`은 `low`로는 노드당 4장이나 8장을 받고, `steinegger` QoS로는 1, 2, 4, 8장을 받습니다. CPU만 쓰는 잡도 받습니다.
- 모든 GPU 잡의 최대 실행 시간은 하루입니다. 더 긴 학습은 체크포인트를 남기고 이어서 다시 제출하세요.

### 제출한 잡이 가는 곳 { #gpu-routing }

제출할 때 클러스터가 GPU 종류와 노드당 수를 보고 그 수를 받는 파티션으로 보냅니다. `--partition`은 적지 않아도 됩니다.

| 이렇게 내면 | 가는 파티션 | QoS |
|---|---|---|
| `--gres=gpu:h100:4` 또는 `--gpus-per-node=4` | `h100x4` | `low` |
| `--gres=gpu:h100:8` 또는 `--gpus-per-node=8` | `h100x8` | `low` |
| `--gres=gpu:h100:8 --qos=high` | `h100x8` | `high` |
| `--gres=gpu:h200:4`, `--gres=gpu:h200:8` | `h200` | `low` |
| `--gres=gpu:h200:2 --qos=steinegger` | `h200` | `steinegger` |
| GPU 없이 `--cpus-per-task=8` | `cpu` | `--time`에 따라 `short`, `medium`, `long` |
| GPU 없이 `--partition=h100x4 --cpus-per-task=8` | `h100x4` | `low` |

받지 않는 수를 요청하면 제출할 때 바로 거부되고, 그 파티션이 받는 수가 함께 나옵니다.

```text
$ sbatch --gres=gpu:h100:2 train.sh
sbatch: error: 2 GPUs per node is not taken. Partition h100x8 takes 8, h100x4 takes 4 GPUs per node.

$ sbatch --gres=gpu:h200:2 train.sh
sbatch: error: 2 GPUs per node is not taken. Partition h200 takes 4 or 8 GPUs per node.
```

여러 노드를 쓰는 잡은 `-N`으로 노드 수를 적고, 노드마다 같은 수를 요청합니다(예: `-N 2 --gres=gpu:h100:8`).
`--gpus=16`처럼 잡 전체 수만 적고 `-N`을 빼면 노드 하나에 16장을 요청한 것으로 보고 거부합니다.

### GPU에 붙는 CPU와 메모리 { #gpu-cpu-mem }

- GPU 잡의 CPU와 메모리는 GPU 수에 맞춰 정해진 만큼 붙습니다. GPU 1장마다 CPU 24개(물리 코어 12개)와, CPU 하나에
  9280 MiB씩 메모리가 붙습니다. GPU 4장 잡은 CPU 96개와 메모리 약 870 GiB를 받습니다.
- `--mem`, `--mem-per-cpu`, `--mem-per-gpu`는 거부되고, `--cpus-per-task`, `--cpus-per-gpu`, `--exclusive`는 무시됩니다.
  태스크는 GPU 수보다 많을 수 없습니다.
- CPU 노드의 CPU만 쓰는 잡은 CPU 하나에 4320 MiB씩 메모리가 붙습니다. 메모리가 더 필요하면 CPU를 더 요청하세요.
- GPU 노드에서 CPU만 쓰는 잡은 GPU 몫으로 묶이지 않은 CPU만 쓸 수 있습니다. 노드 하나에서 받을 수 있는 가장 큰 크기는
  아래 링크의 예시에 있습니다. QoS는 `low`라서
  `high` 잡에 밀려날 수 있습니다. -> [GPU 노드에서 CPU만 쓰는 잡](../start/first-job.md#cpu-on-gpu)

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
--gres=gpu:TYPE:N                노드당 GPU 종류와 수 (파티션은 이것으로 정해짐)
--qos=high                       밀려나지 않는 GPU 잡 (한 사람에 하나)
--partition=NAME                 파티션 (보통 생략)
--cpus-per-task=N                태스크당 CPU (CPU 잡만, 메모리는 CPU 수에 맞춰 붙음)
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

# 컨테이너: 잡 안의 srun에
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
