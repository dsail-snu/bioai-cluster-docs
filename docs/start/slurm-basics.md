# Slurm 기초

Slurm을 처음 쓰는 사람을 위해 기본 개념과 명령을 실습과 함께 설명합니다.

## Slurm을 쓰는 이유

여러 사람이 노드에 직접 접속해 코드를 실행하면 이런 문제가 생깁니다.

- 누가 어떤 CPU와 GPU를 쓰는지 알 수 없습니다.
- 두 사람이 같은 GPU를 동시에 쓰다가 메모리가 부족해 둘 다 실패합니다.
- 자원이 비어도 누가 먼저 쓸지 정할 수 없습니다.

**Slurm**은 이런 문제를 해결하는 작업 스케줄러입니다.
필요한 자원과 시간, 실행할 명령을 스크립트에 적어 **잡**으로 제출하면 Slurm이 다음 순서로 처리합니다.

1. 조건에 맞는 빈 노드 찾기
2. 요청한 자원을 내 잡에 독점 할당
3. 스크립트 실행
4. 잡이 끝나면 자원 회수

!!! tip "비유"
    Slurm은 식당에서 자리를 안내하는 직원과 비슷합니다. 빈자리를 직접 찾아다닐 필요 없이, 인원을 말하고 기다리면 자리가 나는 대로 안내해 줍니다.

## 기본 용어 { #꼭-알아야-할-용어 }

| 용어 | 뜻 |
|------|-----|
| **Job** | 제출한 작업 하나. 고유 번호(JOBID)로 구분 |
| **Partition** | 노드 묶음. CPU 노드는 `cpu`, GPU 노드는 `h100x4`, `h100x8`, `h200`. GPU 잡의 파티션은 GPU 종류와 수에 따라 자동 결정 -> [파티션](../reference/slurm.md#partitions) |
| **Account** | 사용량을 집계하는 단위. GPU 잡은 `gpu`, 나머지는 `cpu`로 자동 결정(`--account` 지정 불필요) -> [계정](../reference/slurm.md#accounts) |
| **QoS** | 우선순위, 최대 실행 시간, 한도를 정하는 등급. CPU 잡은 `--time`이 짧은 순서로 `high`, `medium`, `low` 중 하나. GPU 잡은 기본 `low`(`--qos=high`로 변경 가능). 내 QoS는 `qos`로 확인 -> [QoS](../reference/slurm.md#qos) |
| **Preemption** | 선점. 우선순위 단계가 더 높은 QoS의 잡이 다른 잡을 중단하고 그 자원을 쓰는 것. GPU 노드에서는 `high`와 `steinegger`가 `low`를, CPU 노드에서는 `high`가 `medium`과 `low`를, `medium`이 `low`를 선점. 선점된 잡은 큐로 돌아가 처음부터 다시 실행 -> [선점](../reference/slurm.md#preemption) |
| **GRES** | GPU 같은 특수 자원. `--gres=gpu:h100:4`는 노드당 H100 GPU 4장 |

## 가장 많이 쓰는 명령 { #가장-많이-쓰는-명령-4개 }

| 명령 | 역할 |
|------|-----------|
| `sbatch` | 스크립트를 큐에 제출. 이 클러스터의 모든 계산에 사용 |
| `squeue` | 큐에 있는 잡 조회 |
| `scancel` | 잡 취소 |
| `sacct` | 끝난 잡의 기록 조회 |

여기에 노드 상태를 보는 `sinfo`와 클러스터 전용 명령 `sq`, `qos`, `usage`까지 알아 두면 충분합니다.

!!! note "`srun`과 `salloc`"
    `srun`이나 `salloc`으로 여는 대화형 잡은 제출할 때 거부됩니다.
    잡 스크립트 **안에서** 쓰는 `srun`은 그 잡의 자원으로 실행되므로 괜찮습니다.

## 실습 1: `sq`, `sinfo`, `squeue`로 자원 현황 보기

```bash
sq                                       # 큐에 있는 잡, 파티션별로 남은 CPU, 메모리, GPU
sinfo                                    # 파티션별 노드 상태 요약
sinfo -o "%P %.6D %.10c %.10m %.20G %t"  # 파티션/노드 수/CPU/메모리/GRES/상태
squeue --me                              # 내 잡만
```

`squeue`의 ST 열에는 잡의 상태가 나옵니다. `R`은 실행 중(Running), `PD`는 대기 중(Pending), `CG`는 종료 처리 중(Completing)입니다.
대기 중인 잡은 NODELIST(REASON) 열에 대기 이유가 나옵니다(예: `Resources`, `Priority`). -> [문제 해결](../guide/troubleshooting.md#pending)

## 실습 2: `sbatch`로 배치 잡 제출하기

제출한 잡은 큐에서 기다리다가 차례가 되면 실행되고, 출력은 파일에 저장됩니다. 접속을 끊어도 잡은 계속 실행됩니다.

아래 내용으로 `hello.sh` 파일을 만드세요.

```bash
#!/bin/bash
#SBATCH --job-name=hello             # 잡 이름
#SBATCH --cpus-per-task=4            # CPU 4개
#SBATCH --time=00:10:00              # 최대 실행 시간. 짧을수록 빨리 시작
#SBATCH --output=logs/%x-%j.out      # 표준 출력 로그 (%x=잡 이름, %j=JOBID)
#SBATCH --error=logs/%x-%j.err       # 표준 오류 로그

echo "Host: $(hostname)  |  Job: $SLURM_JOB_ID  |  CPUs: $SLURM_CPUS_PER_TASK"
python -c "import os; print(len(os.sched_getaffinity(0)), 'CPUs visible')"
```

잡을 제출하고 결과를 확인하세요.

```bash
mkdir -p logs
sbatch hello.sh                  # -> Submitted batch job <JOBID>
squeue --me                      # 상태 보기 (PD -> R -> 목록에서 사라지면 종료)
tail -f logs/hello-<JOBID>.out   # 로그 실시간 보기
```

`#SBATCH`로 시작하는 줄은 주석처럼 보이지만 **Slurm 지시문**입니다. 스크립트 맨 위, 첫 명령보다 앞에 적으세요. 자주 쓰는 지시문은 아래와 같습니다.

| 지시문 | 의미 |
|--------|------|
| `--job-name=NAME` | 잡 이름(`squeue`에 표시) |
| `--gres=gpu:TYPE:N` | 노드당 GPU 종류와 수. 파티션마다 정해진 수만 가능하고, 이 값에 따라 파티션이 결정됨 |
| `--cpus-per-task=N` | 태스크당 CPU 수(CPU 잡). 메모리는 CPU 수에 비례해 자동 할당되며 `--mem`은 지정 불가 |
| `--time=D-HH:MM:SS` | 최대 실행 시간. 필요한 만큼만 지정. CPU 잡은 이 값에 따라 QoS가 결정됨 |
| `--qos=high` | 선점되지 않는 GPU 잡. 사용자당 동시에 1개만 실행 |
| `--output=` / `--error=` | 로그 파일. `%x`=잡 이름, `%j`=JOBID, `%N`=노드 이름 |
| `--array=0-9` | 배열 잡(같은 스크립트를 여러 번 실행) -> [잡 레시피](../guide/job-recipes.md#array) |

GPU 잡 예시는 [첫 잡 제출하기](first-job.md#gpu), 그 밖의 스크립트는 [잡 레시피](../guide/job-recipes.md)에 있습니다.

## 잡 취소, 상태, 기록

```bash
scancel <JOBID>              # 특정 잡 취소
scancel --me                 # 내 모든 잡 취소
scancel --me --state=PD      # 대기 중인 내 잡만 취소

scontrol show job <JOBID>    # 잡 상세 (요청 자원, 할당 노드, 상태 이유 등)

# 끝난 잡의 기록 보기
sacct -j <JOBID> --format=JobID,JobName,State,Elapsed,AllocTRES%40
sacct --starttime=today      # 오늘 내 잡
```

`squeue`에는 대기 중이거나 실행 중인 잡만 나옵니다. 끝난 잡의 종료 상태, 사용한 자원, 실행 시간은 `sacct`로 확인하세요.

## 기억할 점 { #특히-기억할-점 }

1. **모든 계산은 `sbatch`로 제출하세요.** 로그인 노드에서 직접 실행하지 마세요.
2. **GPU 잡에는 GPU 종류와 수만 지정하세요(`--gres=gpu:h100:4`).** GPU 수는 파티션마다 정해진 수로만 요청할 수 있고, 파티션, QoS, 계정은 클러스터가 정합니다. -> [GPU 잡](first-job.md#gpu)
3. **`--time`은 실제 소요 시간에 가깝게 지정하세요.** 짧은 잡일수록 빈자리에 먼저 들어가 일찍 시작합니다.
4. **선점될 수 있는 잡(`low`, `medium`)은 체크포인트를 저장하세요.** 선점되면 처음부터 다시 실행됩니다. -> [체크포인트와 재시작](../guide/job-recipes.md#checkpoint)
5. **GPU를 할당받으면 바로, 모두 쓰세요.** 한 장이라도 쓰지 않으면 잡이 자동으로 취소됩니다. -> [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](../policy/rules.md#gpu-idle)

## 다음 단계

- 복사해서 쓰는 스크립트: [잡 레시피](../guide/job-recipes.md)
- 파티션, QoS, 선점, 우선순위: [Slurm 레퍼런스](../reference/slurm.md)
- 소프트웨어 환경: [소프트웨어 모듈](../guide/modules.md), [컨테이너](../guide/containers.md)
