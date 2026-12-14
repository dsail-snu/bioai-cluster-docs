# Slurm 기초

Slurm을 **한 번도 써 보지 않은 사람**을 위한 문서입니다. 개념부터 첫 잡 실행까지 차근차근 갑니다.

## Slurm을 쓰는 이유

컴퓨팅 노드에 바로 접속해서 쓰지 않고 Slurm을 거치는 이유입니다.

여러 사람이 여러 대의 노드를 나눠 씁니다. 각자 마음대로 노드에 접속해서 코드를 실행하면:

- 누가 어떤 CPU와 GPU를 쓰는지 알 수 없고,
- 두 사람이 같은 GPU를 동시에 써서 메모리 부족으로 둘 다 죽고,
- 자원이 비어도 누가 먼저 쓸지 정리가 안 됩니다.

**Slurm**은 이 문제를 해결하는 **작업 스케줄러**입니다.
"CPU 8개, 하루 동안 주세요. 이 스크립트를 실행해 주세요"라고 **잡을 제출**하기만 하면 Slurm이:

1. 조건에 맞는 빈 노드를 찾고,
2. 그 자원을 나에게 **독점 할당**하고,
3. 스크립트를 실행하고,
4. 끝나면 자원을 회수합니다.

!!! tip "비유"
    Slurm은 **식당의 웨이터**입니다. 빈자리를 직접 찾아 앉는 게 아니라, 웨이터에게 "몇 명이요" 하고 줄을 서면
    자리가 나는 대로 안내해 줍니다.

## 꼭 알아야 할 용어

| 용어 | 뜻 |
|------|-----|
| **Job** | 내가 제출하는 작업 하나. 잡마다 고유 번호인 JOBID가 붙습니다. |
| **Partition** | 노드들의 묶음. 이 클러스터에는 CPU 노드의 `cpu`, GPU 노드의 `h100x4`, `h100x8`, `h200`이 있습니다. GPU 잡은 요청한 GPU 종류와 수로 파티션이 정해지므로 적지 않아도 됩니다. -> [파티션](../reference/slurm.md#partitions) |
| **Account** | 사용량을 묶어 세는 단위. 제출할 때 클러스터가 정합니다. GPU를 요청한 잡은 `gpu`, 요청하지 않은 잡은 `cpu`입니다. `--account`는 적지 않습니다. -> [계정](../reference/slurm.md#accounts) |
| **QoS** | 잡의 우선순위, 최대 실행 시간, 한도를 정하는 등급. CPU 잡은 `--time`으로 `short`, `medium`, `long` 가운데 하나가 정해지고, GPU 잡은 기본이 `low`이며 `--qos=high`를 적으면 `high`입니다. 내 것은 **`qos`**로 확인합니다. -> [QoS](../reference/slurm.md#qos) |
| **Preemption** | 한 QoS의 잡이 그 QoS가 밀어낼 수 있는 QoS의 잡을 밀어내고 그 자원을 쓰는 것. 파티션이 아니라 QoS로 정해집니다. `high`는 `low`를, `short`는 `medium`과 `long`을, `medium`은 `long`을 밀어냅니다. 밀려난 잡은 큐로 돌아가 처음부터 다시 실행됩니다. -> [선점](../reference/slurm.md#preemption) |
| **GRES** | GPU 같은 특수 자원. `--gres=gpu:h100:4`는 "노드당 H100 GPU 4장"입니다. |

## 가장 많이 쓰는 명령 4개

| 명령 | 한 줄 설명 |
|------|-----------|
| `sbatch` | **스크립트를 큐에 제출**합니다. 이 클러스터의 모든 계산은 이것으로 냅니다. |
| `squeue` | 큐에 어떤 잡들이 있는지 봅니다. |
| `scancel` | 잡을 취소합니다. |
| `sacct` | 끝난 잡의 기록을 봅니다. |

여기에 자원 현황을 보는 `sinfo`와 클러스터가 따로 주는 `sq`, `qos`, `usage`까지 알면 일상 사용은 충분합니다.

!!! note "`srun`과 `salloc`"
    `srun`과 `salloc`으로 여는 대화형 잡은 이 클러스터에서 쓰지 않습니다(제출할 때 거부됩니다).
    잡 스크립트 **안에서** 쓰는 `srun`은 그 잡의 자원 안에서 명령을 실행하는 것이므로 괜찮습니다.

## 실습 1: `sq`, `sinfo`, `squeue`로 자원 현황 보기

```bash
sq                                       # 내 잡, 파티션별로 남은 CPU, 메모리, GPU
sinfo                                    # 파티션별 노드 상태 요약
sinfo -o "%P %.6D %.10c %.10m %.20G %t"  # 파티션/노드 수/CPU/메모리/GRES/상태
squeue --me                              # 내 잡만
```

`squeue`의 ST 열: `R`(Running, 실행 중), `PD`(Pending, 대기 중), `CG`(Completing, 마무리 중).
대기 중이면 NODELIST(REASON) 열에 **왜 대기하는지** 이유가 나옵니다(예: `Resources`, `Priority`). -> [문제 해결](../guide/troubleshooting.md#pending)

## 실습 2: `sbatch`로 배치 잡 제출하기

제출하면 큐에 들어가고, 차례가 되면 알아서 실행되고, 출력은 파일로 저장됩니다. 셸을 켜 두지 않아도 됩니다.

`hello.sh` 파일:

```bash
#!/bin/bash
#SBATCH --job-name=hello             # 잡 이름
#SBATCH --cpus-per-task=4            # CPU 4개
#SBATCH --time=00:10:00              # 최대 실행 시간. 짧을수록 빨리 시작됩니다
#SBATCH --output=logs/%x-%j.out      # 표준 출력 로그 (%x=잡 이름, %j=JOBID)
#SBATCH --error=logs/%x-%j.err       # 표준 오류 로그

echo "Host: $(hostname)  |  Job: $SLURM_JOB_ID  |  CPUs: $SLURM_CPUS_PER_TASK"
python -c "import os; print(len(os.sched_getaffinity(0)), 'CPUs visible')"
```

제출하고 확인합니다.

```bash
mkdir -p logs
sbatch hello.sh                  # -> Submitted batch job <JOBID>
squeue --me                      # 상태 보기 (PD -> R -> 사라지면 완료)
tail -f logs/hello-<JOBID>.out   # 로그 실시간 보기
```

**`#SBATCH` 줄이 핵심입니다.** `#`로 시작하지만 주석이 아니라 Slurm 지시문입니다. 스크립트 맨 위, 실제 명령보다
먼저 와야 합니다. 자주 쓰는 지시문:

| 지시문 | 의미 |
|--------|------|
| `--job-name=NAME` | 잡 이름 (`squeue`에 표시) |
| `--gres=gpu:TYPE:N` | 노드당 GPU 종류와 수. 파티션마다 정해진 수만 되고, 파티션은 이것으로 정해집니다 |
| `--cpus-per-task=N` | 태스크당 CPU 수 (CPU 잡). 메모리는 CPU 수에 맞춰 붙고, `--mem`은 적을 수 없습니다 |
| `--time=D-HH:MM:SS` | 최대 실행 시간. 필요한 만큼만. CPU 잡은 이것으로 QoS가 정해집니다 |
| `--qos=high` | 밀려나지 않는 GPU 잡. 한 사람이 한 번에 하나만 |
| `--output=` / `--error=` | 로그 파일. `%x`=잡 이름, `%j`=JOBID, `%N`=노드 이름 |
| `--array=0-9` | 배열 잡(같은 스크립트를 여러 번). -> [잡 레시피](../guide/job-recipes.md#array) |

GPU 잡 예시는 [첫 잡 제출하기](first-job.md#gpu)에, 복사해서 바로 쓰는 다양한 템플릿은 [잡 레시피](../guide/job-recipes.md)에 있습니다.

## 잡 취소, 상태, 기록

```bash
scancel <JOBID>              # 특정 잡 취소
scancel --me                 # 내 모든 잡 취소
scancel --me --state=PD      # 내 대기 중 잡만 취소

scontrol show job <JOBID>    # 잡 상세 (요청 자원, 할당 노드, 상태 이유 등)

# 끝난 잡의 기록 보기
sacct -j <JOBID> --format=JobID,JobName,State,Elapsed,AllocTRES%40
sacct --starttime=today      # 오늘 내 잡들
```

`sacct`는 **이미 끝난 잡**도 보여 줍니다(`squeue`는 진행 중인 것만). 실패 원인, 사용 자원, 걸린 시간 확인에 유용합니다.

## 특히 기억할 점

1. **모든 계산은 `sbatch`로 냅니다.** 로그인 노드에서 바로 돌리지 않습니다.
2. **GPU 잡은 GPU 종류와 정해진 수만 적습니다(`--gres=gpu:h100:4`).** 파티션, QoS, 계정은 클러스터가 정합니다. -> [GPU 잡](first-job.md#gpu)
3. **`--time`을 현실적으로 적으세요.** 짧을수록 빈틈에 먼저 들어갑니다.
4. **밀려날 수 있는 잡(`low`, `medium`, `long`)은 체크포인트를 남기세요.** -> [체크포인트와 재시작](../guide/job-recipes.md#checkpoint)
5. **GPU를 받았으면 바로 쓰세요.** <!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->은 취소됩니다. -> [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](../policy/rules.md#gpu-idle)

## 다음 단계

- 복사해서 쓰는 스크립트 모음 -> [잡 레시피](../guide/job-recipes.md)
- 파티션, QoS, 선점, 우선순위 전부 -> [Slurm 레퍼런스](../reference/slurm.md)
- 소프트웨어 환경 -> [소프트웨어 모듈](../guide/modules.md), [컨테이너](../guide/containers.md)
