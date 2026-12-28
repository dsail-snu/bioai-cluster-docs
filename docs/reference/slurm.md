# Slurm 레퍼런스

파티션과 QoS, 우선순위, 선점, 자원 할당의 기준과 명령 옵션을 정리한 문서입니다. Slurm이 처음이라면 [Slurm 기초](../start/slurm-basics.md)부터 읽어 보세요.

## 클러스터 구성 { #hardware }

| 항목 | 내용 | 확인 명령 |
|---|---|---|
| 운영체제 | Rocky Linux 9.7(로그인 노드, 컴퓨팅 노드 공통) | `cat /etc/os-release` |
| 스케줄러 | Slurm 26.05 | `sinfo --version` |
| 공유 파일시스템 | IBM Storage Scale(GPFS): `/home`, `/data`, 공용 소프트웨어 | `df -h /home /data` |
| 환경 모듈 | Lmod 9.5, OpenHPC 소프트웨어 | `module --version` |

<!-- BEGIN GENERATED: partitions:hardware -->
| 파티션 | 노드 | 노드당 CPU | 노드당 메모리 | 노드당 GPU |
|---|---|---|---|---|
| `cpu` | 20대 | 112개 | 503 GiB | - |
| `h100x8` | 2대 | 224개 | 2,015 GiB | H100 8장 |
| `h100x4` | 5대 | 224개 | 2,015 GiB | H100 8장 |
| `h200` | 1대 | 224개 | 2,015 GiB | H200 8장 |
<!-- END GENERATED: partitions:hardware -->

- **GPU 메모리**: H100은 장당 80 GB, H200은 장당 141 GB입니다.
- **`h100x4`의 GPU**: 노드마다 8장이 있어, GPU 4장을 쓰는 잡 2개가 한 노드에서 함께 실행됩니다.
- **실제로 쓸 수 있는 양**: CPU와 메모리 일부는 시스템용이라 표보다 조금 적습니다. 현재 남은 양은 `sq`로 확인하세요.

### CPU와 코어 { #cpus-and-cores }

Slurm은 하드웨어 스레드 1개를 CPU 1개로 셉니다. 물리 코어마다 스레드가 2개이므로, 표의 CPU 112개는 물리 코어 56개입니다.
CPU는 물리 코어 단위로 2개씩 할당되므로, `--cpus-per-task=3`을 요청하면 4개가 할당됩니다.
프로그램의 스레드 수는 할당받은 CPU 수(`$SLURM_CPUS_PER_TASK`)에 맞추세요. -> [CPU 스레드 수와 빌드 병렬 수](../guide/job-recipes.md#cpu-스레드-수와-빌드-병렬-수)

## 명령어 목록 { #명령어-전체 }

| 명령 | 용도 |
|---|---|
| `sbatch` | 배치 스크립트 제출 |
| `srun` | 잡 스크립트 안에서 명령 실행 |
| `squeue` | 대기 중인 잡과 실행 중인 잡 조회 |
| `scancel` | 잡 취소 |
| `sinfo` | 노드와 파티션 상태 조회 |
| `scontrol` | 잡, 노드, 파티션 상세 조회(`show job`, `show node`, `show partition`) |
| `sacct` | **끝난 잡을 포함한** 기록 조회 |
| `sstat` | 실행 중인 잡의 자원 사용량 조회 |
| `sprio` | 대기 중인 잡의 우선순위 구성 조회 |
| `sshare` | Fairshare 점수 조회 |
| `sacctmgr` | 계정, 사용자, QoS, 연결 정보(association) 조회 |
| `sreport` | 기간별 사용량 조회 |

이 클러스터 전용 명령은 아래와 같습니다.

<!-- BEGIN GENERATED: commands:table -->
| 명령 | 내용 |
|---|---|
| `qos` | 쓸 수 있는 QoS와 사용자당 한도 |
| `sq` | 큐, 사용자별 사용 자원, 파티션별 남은 자원 |
| `usage` | 모든 규칙과 한도별 내 현황 |
| `usage gpu` | 실행 중이거나 종료된 잡의 GPU 사용률, SM 활동, 메모리, 전력 |
| `usage storage` | 내 사용량과 파일 수, 경고 수준과 한도 |
| `usage io` | 내 잡과 로그인 노드 세션의 I/O |
| `usage submit` | 실행 자원 한도, 제출 잡 한도, 새 잡 거부 여부와 이유 |
| `usage login-node` | 이 로그인 노드의 내 CPU, 메모리, 프로세스 수, /tmp 사용량과 사용자별 한도 |
| `usage actions` | 최근 규칙이 내게 한 자동 조치 |
<!-- END GENERATED: commands:table -->

### 클러스터 명령의 옵션

클러스터 전용 명령의 옵션입니다. 각 명령의 `--help`로도 확인할 수 있습니다.

<!-- BEGIN GENERATED: options:all -->
#### `qos`의 옵션

| 옵션 | 설명 |
|---|---|
| `-m`, `--me` | only the QoS you may submit against |
| `-a`, `--all` | include QoS held by no user |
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
| `-a`, `--all` | everything: everyone's jobs (--queue all), USERS, every pool's nodes, and after this cluster each other one its accounting database serves |
| `--no-queue` | no job list (--queue none) |
| `-U`, `--users` | who holds what (each GPU type under a high QoS and a low one), each user's share of the GPUs (기본: 끔) |
| `--teams` | with USERS, each user's team and each team's high QoS quota in use (기본: 끔) |
| `-W`, `--why` | why jobs wait: reason families, then Slurm's codes and its words for each |
| `--resources` | the CPU / memory / GPU table |
| `-d`, `--detail` | full node states and reasons, and who is behind each pending reason |
| `--group` | pending jobs above running ones, each by pool; then by node and QoS, or the pending by priority (--no-group: job ID order) |
| `--start` | only the pending jobs, with when Slurm expects each to start (empty: not worked out yet), the first to start first |
| `-S`, `--sort` `COLUMNS` | the job list by these columns, a - before one for the largest first, as --sort=-prio (id, name, user, state, partition, qos, nodes, cpu, gres, time, limit, prio, start) |
| `-r`, `--array` | each waiting task of a job array on a line of its own |
| `--split` | break each pool into the partitions it is split across |
| `--cpu-nodes` | the nodes of pools without GPUs, not only their totals (기본: 끔) |
| `--pool-order` `BY` | the pools without GPUs, then the others by their GPUs (gpus: the oldest generation first) or by their nodes' numbers (nodes) (기본: `gpus`) |
| `--view` `WHICH` | the resource table: grouped (pools, their nodes), partitions, nodes or gpus (기본: `grouped`) |
| `-P`, `--partitions` | pool totals only (--view partitions) |
| `-N`, `--nodes`, `--show-nodes` | a flat node list, as in sinfo -N (--view nodes) |
| `-G`, `--gpus` | each GPU of each node: its type, who holds it and for how long, and from the monitoring stack what it does now and who uses it outside Slurm (--view gpus) |
| `--gres` `NAME` | the generic resource to count (default: the one most nodes have) |
| `-i`, `--interval` `SEC`, `--iterate` `SEC` | redraw in place every SEC seconds (at least 2): arrows and PgUp/PgDn move, q stops; while Slurm fails or does not answer, the wait doubles, up to 60s or SEC if longer |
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
| `-a`, `--all` | every rule on a line of its own, those with nothing of yours too |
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

#### `usage actions`의 옵션

| 옵션 | 설명 |
|---|---|
| `-u`, `--user` `NAME` | someone else's instead of yours |
| `--brief` | the rules that acted alone, nothing when none did or Prometheus is slow: the lines a login prints |
| `--json` | one object, schema 1 (below), with window_days and actions: rule, title, count, last, check |
| `--theme` `FLAVOUR` | catppuccin flavour: mocha (default), macchiato, frappe, latte. $CLUSTER_THEME sets it for every cluster command |
| `--themes` | list the flavours with a swatch |
| `--color` `WHEN`, `--colour` `WHEN` | always, never or auto (default; $NO_COLOR is honoured) |
| `--no-color`, `--no-colour` | the same as --color never |
| `--ascii` | ASCII glyphs for terminals without UTF-8 |
| `--wide` | every column at full width, whatever the terminal fits |
<!-- END GENERATED: options:all -->

## 파티션 { #partitions }

<!-- BEGIN GENERATED: partitions:table -->
| 파티션 | 최대 실행 시간 | 노드 | 노드당 GPU | 사용 가능한 QoS |
|---|---|---|---|---|
| `cpu` (기본) | 30일 | 20대 | - | `low`, `medium`, `high` |
| `h100x8` | 하루 | 2대 | 8개만 | `low`, `high` |
| `h100x4` | 하루 | 5대 | 4개만 | `low`, `high` |
| `h200` | 하루 | 1대 | 4개, 8개만 | `low`, `high`, `steinegger` |
<!-- END GENERATED: partitions:table -->

- **파티션 지정**: 보통은 지정하지 않아도 됩니다. CPU 잡은 `cpu`로, GPU 잡은 GPU 종류와 수에 맞는 파티션으로 자동 제출됩니다.
- **노드당 GPU**: 표에 있는 수로만 요청할 수 있습니다. -> [GPU 잡](../start/first-job.md#gpu)
- **현재 설정**: `scontrol show partition <이름>`으로 확인하세요.

## QoS { #qos }

QoS(Quality of Service)는 잡의 우선순위 단계, 최대 실행 시간, 사용자별 한도, 선점 관계를 정하는 등급입니다.
제출할 때 자동으로 정해지므로 보통은 `--qos`를 지정하지 않아도 됩니다.

<!-- BEGIN GENERATED: qos:table -->
| QoS | 파티션 | 단계 | 선점하는 QoS | 최대 실행 시간 | 사용자당 CPU | 사용자당 동시 실행 잡 | 대상 잡 |
|---|---|---|---|---|---|---|---|
| `low` | `cpu`, `h100x8`, `h100x4`, `h200` | 1 | 없음 | `cpu`: 30일<br>`h100x8`, `h100x4`, `h200`: 하루 | 1,024개 (CPU 잡만 집계) | - | `--time`이 7일보다 긴 CPU 잡, GPU 파티션에서 `--qos`를 지정하지 않은 잡 |
| `medium` | `cpu` | 2 | `low` | 7일 | 512개 | - | `--time`이 7일 이하인 CPU 잡 |
| `high` | `cpu`, `h100x8`, `h100x4`, `h200` | 3 | `low`, `medium` | 하루 | 256개 (CPU 잡만 집계) | `high`, `steinegger` 합산 1개 (GPU 잡만 집계) | `--time`이 하루 이하인 CPU 잡 (`--time`을 지정하지 않은 잡 포함), `--qos=high` 옵션을 지정한 GPU 잡 |
| `steinegger` | `h200` | 4 | `low`, `medium` | 7일 | - | `high`, `steinegger` 합산 1개 | `--qos=steinegger` 옵션을 지정한 잡 (승인받은 사용자만) |
<!-- END GENERATED: qos:table -->

- **단계**: 단계가 높은 잡이 먼저 시작합니다. 단계가 같으면 최근 사용량이 적은 사용자의 잡이 먼저 시작합니다. -> [우선순위](#priority)
- **선점**: 자원이 부족하면 잡이 표의 '선점하는 QoS' 열에 있는 QoS의 잡을 중단시키고 먼저 시작합니다. -> [선점](#preemption)
- **CPU 잡**: `--time`이 짧을수록 단계가 높은 QoS로 실행되고, 사용자당 CPU 한도는 낮습니다.
- **GPU 잡**: `--qos`를 지정하지 않으면 `low`로 실행됩니다. GPU 잡이 쓰는 CPU는 사용자당 CPU 한도에 포함되지 않습니다.
- **실행 자원 한도**: 한도만큼 잡이 실행 중이면 다음 잡은 앞선 잡이 끝날 때까지 대기합니다. 대기 이유는 `QOSMaxLicensePerUser`로 표시됩니다(`medium`은 `QOSMaxCpuPerUserLimit`).
- **`steinegger`**: `h200`에서 `high`보다 먼저 시작합니다. 실행 중인 `high` 잡은 선점하지 않습니다. 노드당 GPU를 1, 2, 4, 8장 요청할 수 있습니다. 최대 실행 시간은 파티션 대신 QoS 표의 값이 적용됩니다.
- **한도를 초과하는 요청**: 잡 하나의 요청이 QoS 한도를 초과하면 제출이 거부됩니다(예: `--qos=high --time=3-00:00:00`).

내가 쓸 수 있는 QoS와 한도는 `qos`로, 한도별로 지금 쓰고 있는 자원은 `usage submit`으로 확인하세요.

```bash
qos                  # QoS별 우선순위, 선점 관계, 최대 실행 시간, 사용자당 한도
qos --help           # 전체 옵션
```

Slurm 설정값을 직접 보려면 아래 명령을 실행하세요.

```bash
sacctmgr show assoc user=$USER format=Account,User,QOS%50,MaxJobs,MaxSubmit
sacctmgr show qos format=Name,Priority,Preempt,MaxWall,MaxTRESPU%30,Flags%30
```

### 계정 { #accounts }

계정은 사용량을 집계하는 단위입니다. 모든 사용자에게 `cpu`와 `gpu` 계정이 있습니다.
CPU 노드의 잡은 `cpu`, GPU 노드의 잡은 `gpu` 계정으로 자동 집계되므로 `--account`는 지정하지 않아도 됩니다.
GPU 노드에서 CPU만 쓰는 잡도 `gpu` 계정으로 집계됩니다. 따라서 CPU 노드의 사용량은 GPU 노드의 대기 순서에 영향을 주지 않습니다.

위 `sacctmgr` 출력의 `MaxSubmit`은 계정별 제출 잡 한도입니다. 대기 중인 잡과 실행 중인 잡을 합친 수이며, 한도를 초과하면 제출이 거부됩니다.
내 현황은 `usage submit`으로 확인하세요.

## 우선순위 { #priority }

대기 중인 잡의 순서는 QoS 단계와 fairshare로 정해집니다.

| 요소 | 기준 |
|---|---|
| **QoS 단계** | 단계가 높은 QoS의 잡이 우선. 단계마다 10000점(3단계는 30000점대) |
| **Fairshare** | 단계가 같으면 최근 사용량이 적은 사용자가 우선. 0~1000점이며, 많이 쓸수록 내려가고 시간이 지나면 회복 |

- 대기 시간, 잡 크기, 파티션은 순서에 영향을 주지 않습니다. 단계와 fairshare가 같으면 먼저 제출한 잡이 우선합니다.
- fairshare가 아무리 높아도 단계가 더 높은 잡보다 앞설 수 없습니다.
- 사용량은 GPU 잡은 GPU, CPU 잡은 CPU 기준으로 계산합니다. GPU 1장은 CPU 24개로 환산합니다.

### Fairshare 예시 { #fairshare }

A와 B가 같은 시각에 `--gres=gpu:h100:4` 잡을 하나씩 제출했습니다. 둘 다 `low`이므로 QoS 단계는 같습니다.

- 최근 며칠 동안 A는 GPU를 많이 썼고 B는 거의 쓰지 않았다면, B의 fairshare 점수가 더 높습니다.
- 노드가 비면 B의 잡이 먼저 시작합니다. A가 한동안 GPU 사용을 멈추면 A의 점수도 다시 올라갑니다.
- A의 잡이 `high`였다면 fairshare와 관계없이 A의 잡이 먼저 시작합니다.

점수 회복 속도(반감기) 등의 설정은 아래 명령으로 확인하세요.

```bash
scontrol show config | grep -i '^Priority'
```

### Backfill { #backfill }

Backfill은 우선순위가 높은 잡이 자원을 기다리는 동안 작은 잡이나 짧은 잡을 먼저 실행하는 방식입니다. 우선순위가 높은 잡의 시작은 늦어지지 않습니다.
`--time`을 실제 소요 시간에 가깝게 줄이면 잡이 더 빨리 시작할 수 있습니다.

### 내 우선순위 확인 { #내-위치-확인 }

```bash
sprio -j <JOBID> -l      # 특정 잡의 우선순위 구성
sprio -l                 # 대기 중인 모든 잡
sshare -U                # 내 fairshare 점수
```

## 선점 { #preemption }

자원이 부족하면 단계가 높은 QoS의 잡이 선점 대상인 QoS의 잡을 중단시키고 먼저 실행됩니다. 이를 선점이라고 합니다.

### QoS별 선점 관계 { #누가-누구를-선점하나 }

- **CPU 노드**: `high`는 `medium`과 `low`를, `medium`은 `low`를 선점합니다.
- **GPU 노드**: `high`와 `steinegger`는 `low`를 선점합니다. `high`와 `steinegger` 잡은 선점되지 않습니다.

선점될 수 있는 잡(`low`, `medium`)은 체크포인트를 저장하도록 작성하세요. 전체 선점 관계는 [QoS](#qos) 표에 있습니다.

### 선점 과정 { #선점되면-일어나는-일 }

1. <!-- BEGIN GENERATED: slurm:preempt_signal:now -->잡이 선점되면 Slurm이 `--signal`로 지정한 신호를 즉시 보냅니다. 지정하지 않았다면 모든 프로세스에 **SIGTERM**을 보냅니다.<!-- END GENERATED: slurm:preempt_signal:now --> 막 시작한 잡도 선점될 수 있습니다.
2. 선점 후 <!-- BEGIN GENERATED: slurm:sigkill_after_seconds -->240<!-- END GENERATED: slurm:sigkill_after_seconds -->초가 지나도 남아 있는 프로세스는 **SIGKILL**로 종료됩니다.
3. 배치 잡은 큐로 돌아가(**requeue**) 차례가 되면 처음부터 다시 실행됩니다.

<!-- BEGIN GENERATED: slurm:preempt_signal:signal -->Slurm은 `--signal`로 지정한 신호를 시간이 만료되기 전에도, 잡이 선점될 때도 보냅니다. 선점될 때는 `SIGTERM` 대신 이 신호를 즉시 보냅니다.<!-- END GENERATED: slurm:preempt_signal:signal -->
`trap`으로 신호를 받아 체크포인트를 저장할 수 있지만, 그것만으로는 부족합니다. **체크포인트를 주기적으로 저장하고,
다시 시작하면 이어서 실행되도록** 작성하세요. -> [체크포인트와 재시작](../guide/job-recipes.md#checkpoint)

!!! tip "갑자기 `PD`로 돌아간 잡"
    실행 중이던 잡이 대기 상태(`PD`)로 돌아갔다면 선점되었을 수 있습니다.
    `sacct -D -j <JOBID> --format=JobID,State,Reason,Elapsed`에 `PREEMPTED`가 있으면 선점된 잡입니다.
    `-D`(`--duplicates`)를 빼면 가장 최근 실행 기록만 나옵니다.

## GPU 잡의 자원 { #gpu }

GPU 잡에는 **GPU 종류와 노드당 GPU 수만** 지정하세요. 파티션, QoS, 계정, CPU, 메모리는 제출할 때 자동으로 정해집니다.
종류를 지정하지 않으면 `h100`이므로, `--gres=gpu:h100:4`와 `--gpus-per-node=4`는 같은 요청입니다.

### 파티션별 노드당 GPU 수 { #gpu-counts }

<!-- BEGIN GENERATED: policy:gpus_by_partition -->
- `h100x8`: 8
- `h100x4`: 4
- `h200`: 4, 8
<!-- END GENERATED: policy:gpus_by_partition -->

- **`h200`의 예외**: `steinegger` QoS로는 노드당 1, 2, 4, 8장을 요청할 수 있습니다.
- **CPU만 쓰는 잡**: 모든 GPU 파티션에 제출할 수 있습니다.
- **최대 실행 시간**: GPU 잡은 하루입니다. `steinegger` QoS만 더 깁니다([QoS](#qos) 표). 하루보다 긴 학습은 체크포인트를 저장하고, 잡을 다시 제출해 이어서 실행하세요.

### 요청별 파티션과 QoS { #gpu-routing }

`--partition`을 지정하지 않으면 GPU 종류와 노드당 GPU 수에 맞는 파티션으로 제출됩니다.

| 요청 | 파티션 | QoS |
|---|---|---|
| `--gres=gpu:h100:4` 또는 `--gpus-per-node=4` | `h100x4` | `low` |
| `--gres=gpu:h100:8` 또는 `--gpus-per-node=8` | `h100x8` | `low` |
| `--gres=gpu:h100:8 --qos=high` | `h100x8` | `high` |
| `--gres=gpu:h200:4`, `--gres=gpu:h200:8` | `h200` | `low` |
| `--gres=gpu:h200:2 --qos=steinegger` | `h200` | `steinegger` |
| GPU 없이 `--cpus-per-task=8` | `cpu` | `--time`에 따라 `high`, `medium`, `low` |
| GPU 없이 `--partition=h100x4 --cpus-per-task=8` | `h100x4` | `low` |

허용되지 않은 수를 요청하면 제출이 거부되고, 요청 가능한 수가 표시됩니다.

```text
$ sbatch --gres=gpu:h100:2 train.sh
sbatch: error: 2 GPUs per node is not taken. Partition h100x8 takes 8, h100x4 takes 4 GPUs per node.

$ sbatch --gres=gpu:h200:2 train.sh
sbatch: error: 2 GPUs per node is not taken. Partition h200 takes 4 or 8 GPUs per node.
```

여러 노드를 쓰려면 `-N`으로 노드 수를, `--gres`로 노드당 GPU 수를 지정하세요(예: `-N 2 --gres=gpu:h100:8`).
`-N` 없이 `--gpus=16`처럼 잡 전체의 GPU 수만 지정하면 노드 하나에 16장을 요청한 것으로 처리되어 거부됩니다.

### CPU와 메모리 자동 할당 { #gpu-cpu-mem }

- **GPU 잡**: GPU 1장마다 CPU 24개(물리 코어 12개)가, CPU 1개마다 메모리 9280 MiB가 할당됩니다. GPU 4장이면 CPU 96개와 메모리 약 870 GiB입니다.
- **CPU 노드의 잡**: CPU 1개마다 메모리 4320 MiB가 할당됩니다. 메모리가 더 필요하면 CPU를 더 요청하세요.
- **GPU 노드에서 CPU만 쓰는 잡**: GPU 잡용으로 예약된 CPU는 쓸 수 없습니다. QoS는 `low`이므로 `high`나 `steinegger` 잡에 선점될 수 있습니다.
  -> [GPU 노드에서 CPU만 쓰는 잡](../start/first-job.md#cpu-on-gpu)
- **메모리 옵션**: `--mem`, `--mem-per-cpu`, `--mem-per-gpu`를 지정하면 제출이 거부됩니다.
- **GPU 잡의 CPU 옵션**: `--cpus-per-task`, `--cpus-per-gpu`, `--exclusive`는 지정해도 무시됩니다.
- **GPU 잡의 태스크 수**: GPU 수 이하로만 지정할 수 있습니다.

실제로 할당받은 양은 아래 명령으로 확인하세요.

```bash
scontrol show job <JOBID> | grep -i tres
```

### 자원 격리

CPU, GPU, 메모리는 잡마다 격리됩니다.

- `nvidia-smi`에는 내 잡에 할당된 GPU만 나옵니다.
- 할당받은 메모리를 초과하면 그 잡만 메모리 부족(OOM)으로 종료됩니다.
- 노드에서 내 잡이 모두 끝나면 남아 있는 내 프로세스와 임시 파일(`/tmp`, `/dev/shm`)이 정리됩니다.

## 사용량 조회

```bash
# 끝난 잡 상세 (실패 원인 확인)
sacct -j <JOBID> --format=JobID,JobName,Partition,State,ExitCode,Elapsed,AllocTRES%50,MaxRSS,Reason

# 기간 지정
sacct -S <YYYY-MM-DD> -E now -X --format=JobID,JobName,State,Elapsed,AllocTRES%40

# 실행 중인 잡의 메모리, CPU 사용량
sstat -j <JOBID> --format=JobID,MaxRSS,AveCPU,NTasks

# 기간별 사용량
sreport cluster AccountUtilizationByUser user=$USER start=<YYYY-MM-DD> -T cpu,gres/gpu -t hours
```

## 자주 쓰는 옵션 { #options }

```text
# 자원
--gres=gpu:TYPE:N                노드당 GPU 종류와 수 (이 값에 따라 파티션 결정)
--qos=high                       선점되지 않는 GPU 잡 (사용자당 동시 1개)
--partition=NAME                 파티션 (보통 생략)
--cpus-per-task=N                태스크당 CPU (CPU 잡만, 메모리는 CPU 수에 비례)
--nodes=N                        노드 수
--ntasks=N / --ntasks-per-node=N 전체 / 노드당 태스크 수

# 이름, 일정
--job-name=NAME                  잡 이름
--time=D-HH:MM:SS                최대 실행 시간 (짧을수록 backfill에 유리)
--dependency=afterok:JOBID       선행 잡이 성공하면 시작
--array=A-B%C                    배열 잡 (동시 C개)
--requeue                        선점이나 노드 장애 시 다시 큐로
--signal=B:USR1@120              시간 만료 전에 신호 전송(초 단위)

# 입출력, 실행
--output=PATTERN --error=PATTERN %x 잡 이름, %j 잡 ID, %N 노드, %a 배열 인덱스
--chdir=DIR                      작업 디렉터리
--export=ALL|NONE|VAR=<값>        환경 변수 전달

# 컨테이너 (잡 안의 srun에 지정)
--container-image=  --container-mounts=  --container-workdir=
```

- `--time`이 파티션의 최대 실행 시간보다 길면 제출이 거부됩니다. -> [파티션](#partitions)
- 컨테이너 옵션은 [컨테이너](../guide/containers.md)를 참고하세요.
- 전체 옵션은 `sbatch --help`, `srun --help`나 [Slurm 공식 문서](https://slurm.schedmd.com/sbatch.html)를 참고하세요.

## 환경 변수

잡 안에서 자주 쓰는 변수입니다.

| 변수 | 의미 |
|---|---|
| `SLURM_JOB_ID` | 잡 ID |
| `SLURM_JOB_NODELIST` | 할당된 노드 목록 |
| `SLURM_JOB_NUM_NODES` | 노드 수 |
| `SLURM_NTASKS` | 태스크 수 |
| `SLURM_CPUS_PER_TASK` | 태스크당 CPU |
| `SLURM_GPUS_ON_NODE` | 이 노드에서 할당받은 GPU 수 |
| `CUDA_VISIBLE_DEVICES` | 내 잡에 할당된 GPU 번호 |
| `SLURM_ARRAY_TASK_ID` / `SLURM_ARRAY_JOB_ID` | 배열 잡의 태스크 번호, 잡 ID |
| `SLURM_PROCID` / `SLURM_LOCALID` | 분산 실행의 전역 랭크, 로컬 랭크 |
| `SLURM_SUBMIT_DIR` | 잡을 제출한 디렉터리 |
| `SLURM_RESTART_COUNT` | 큐로 돌아가 다시 실행된 횟수 |

## 함께 볼 문서 { #더-읽기 }

- [컨테이너](../guide/containers.md)
- [소프트웨어 모듈](../guide/modules.md)
- [자주 묻는 질문과 문제 해결](../guide/troubleshooting.md)
