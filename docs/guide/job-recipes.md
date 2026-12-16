# 잡 레시피

복사해서 바로 쓰는 `sbatch` 스크립트 모음입니다. 자리표시자만 본인 값으로 바꾸면 됩니다.

!!! warning "공통 원칙"
    - 모든 잡은 [잡 제출 규칙](../policy/rules.md#jobs)을 따라야 합니다. 모든 계산은 `sbatch`로 냅니다.
    - GPU 잡은 GPU 종류와 수(`--gres=gpu:h100:4`)만 적습니다. 파티션, QoS, 계정은 클러스터가 정합니다. -> [GPU 잡](../start/first-job.md#gpu)
    - CPU 잡은 필요한 CPU 수와 `--time`을 적습니다. 메모리는 CPU 수에 맞춰 붙습니다.

| 확인할 값 | 명령 |
|---|---|
| 파티션과 남은 자원 | `sq` |
| 파티션별 최대 실행 시간 | [파티션](../reference/slurm.md#partitions) |
| 내 QoS와 한도 | `qos` |

## CPU 잡 { #cpu }

가장 흔한 형태입니다.

```bash
#!/bin/bash
#SBATCH --job-name=preprocess
#SBATCH --cpus-per-task=16          # 필요한 만큼. 메모리는 CPU 수에 맞춰 붙습니다
#SBATCH --time=12:00:00             # 필요한 만큼만. 짧을수록 빨리 시작됩니다
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
echo "Allocated CPUs: $SLURM_CPUS_PER_TASK on $(hostname)"
python preprocess.py --workers "$SLURM_CPUS_PER_TASK"
```

```bash
mkdir -p logs && sbatch preprocess.sh
```

- `--time`으로 QoS가 정해집니다. 하루 이하면 `short`, 7일 이하면 `medium`, 그보다 길면 `long`이고, 짧을수록 먼저
  시작합니다. `medium`과 `long` 잡은 더 짧은 잡에 밀려날 수 있으니 체크포인트를 남기세요. -> [QoS](../reference/slurm.md#qos)
- 여러 노드에 걸친 MPI 잡은 `--nodes`와 `--ntasks-per-node`를 적고 `srun`으로 실행합니다. -> [MPI 잡](#mpi)

## 한 노드의 GPU 여러 장으로 DDP 학습 { #ddp }

같은 노드의 GPU를 `torchrun`으로 모두 씁니다.

```bash
#!/bin/bash
#SBATCH --job-name=ddp
#SBATCH --gres=gpu:h100:4
#SBATCH --nodes=1
#SBATCH --time=1-00:00:00
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
export PYTHONUNBUFFERED=1           # print 출력이 로그에 바로 찍히게
nvidia-smi

torchrun --standalone --nproc_per_node="$SLURM_GPUS_ON_NODE" train_ddp.py
```

- CPU와 메모리는 GPU 수에 맞춰 정해진 만큼 붙습니다. 데이터로더 워커 수는 `$SLURM_CPUS_ON_NODE`를 GPU 수로 나눠 정하세요.
- 노드 8장을 모두 쓰는 학습은 `--gres=gpu:h100:8`로 냅니다. -> [GPU 잡](../start/first-job.md#gpu)

## MPI 잡 { #mpi }

Open MPI 같은 MPI 프로그램은 잡 안에서 `srun`으로 실행합니다. `mpirun`을 따로 쓰지 않아도 Slurm이 각 노드에 프로세스를 띄웁니다.

```bash
#!/bin/bash
#SBATCH --job-name=mpi
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=32
#SBATCH --cpus-per-task=1
#SBATCH --time=06:00:00
#SBATCH --output=logs/%x-%j.out

module load gnu12/12.2.0 openmpi4/4.1.5   # 빌드할 때 쓴 것과 같은 모듈
srun --mpi=pmix ./my_mpi_program
```

모듈은 [소프트웨어 모듈](modules.md)을 보세요.

## 배열 잡 { #array }

같은 스크립트를 인자만 바꿔 여러 번 돌릴 때(샘플별 처리, 하이퍼파라미터 스윕 등) 씁니다.
태스크 하나하나가 따로 된 잡처럼 자원을 할당받아 실행됩니다.

```bash
#!/bin/bash
#SBATCH --job-name=per-sample
#SBATCH --cpus-per-task=8
#SBATCH --array=0-99%20             # 0~99번 태스크, 동시에 최대 20개만
#SBATCH --time=02:00:00             # 태스크 하나당 상한
#SBATCH --output=logs/%x-%A_%a.out  # %A=배열 잡 ID, %a=태스크 인덱스

set -euo pipefail
SAMPLE=$(sed -n "$((SLURM_ARRAY_TASK_ID + 1))p" samples.txt)
echo "Task $SLURM_ARRAY_TASK_ID -> $SAMPLE"
python process.py "$SAMPLE"
```

!!! tip
    `%20`처럼 **동시 실행 수를 제한**해 주세요. 그래야 다른 사람이 쓸 자원이 남습니다.
    배열 번호는 0부터 1000까지 쓸 수 있습니다(`scontrol show config | grep MaxArraySize`의 값보다 하나 작은 수까지).
    `%`로 묶여 기다리는 태스크는 대기 사유가 `JobArrayTaskLimit`으로 보입니다.
    배열 잡은 태스크 하나하나가 제출 잡 수에 들어갑니다. 내 한도는 `usage submit`으로 봅니다.

## 잡 의존성 { #dependency }

앞 잡이 끝난 뒤에 다음 잡을 시작하게 묶습니다. 전처리 -> 학습 -> 평가 같은 파이프라인에 씁니다.

```bash
PRE=$(sbatch --parsable preprocess.sh)
TRAIN=$(sbatch --parsable --dependency=afterok:$PRE train.sh)
sbatch --dependency=afterok:$TRAIN eval.sh
```

| 조건 | 의미 |
|---|---|
| `afterok:<JOBID>` | 앞 잡이 성공(종료 코드 0)하면 시작 |
| `afternotok:<JOBID>` | 앞 잡이 실패하면 시작 |
| `afterany:<JOBID>` | 성공, 실패와 상관없이 끝나면 시작 |
| `after:<JOBID>` | 앞 잡이 시작되면 시작 |
| `singleton` | 같은 이름의 내 잡이 한 번에 하나씩만 실행 |

- 여러 잡을 기다리려면 `afterok:<JOBID1>:<JOBID2>` 처럼 콜론으로 잇습니다.
- 앞 잡이 실패해 조건을 영영 만족할 수 없으면 뒤 잡은 `DependencyNeverSatisfied`로 대기에 남습니다. `scancel`로 지우세요.

## 체크포인트와 재시작 { #checkpoint }

밀려날 수 있는 파티션의 잡은 [선점](../reference/slurm.md#preemption)되어 큐로 돌아갈 수 있고, 긴 학습은 실행 시간
한도에 걸릴 수 있습니다. 두 경우 모두 잡에 신호가 옵니다.

| 상황 | 받는 신호 | 다시 큐로 |
|---|---|---|
| 선점 | <!-- BEGIN GENERATED: slurm:preempt_signal:cell -->곧바로 `--signal`로 정한 신호(없으면 `SIGTERM`), 유예 시간 뒤 종료<!-- END GENERATED: slurm:preempt_signal:cell --> | Slurm이 자동으로 |
| 시간 만료 직전 | `--signal`로 정한 신호 (아래는 `USR1`) | 스크립트가 직접 `scontrol requeue` |

주기적으로 체크포인트를 저장하고, 시작할 때 마지막 체크포인트에서 이어가도록 만들어 두면 다시 큐에 들어가도 손해가 적습니다.

```bash
#!/bin/bash
#SBATCH --job-name=long-train
#SBATCH --gres=gpu:h100:4
#SBATCH --time=1-00:00:00
#SBATCH --requeue                   # 선점되거나 노드 장애 시 다시 큐로
#SBATCH --open-mode=append          # 재시작해도 로그를 이어 씀
#SBATCH --signal=B:USR1@300         # 종료 300초 전에 배치 셸로 USR1 전송
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
CKPT_DIR=/data/$USER/checkpoints/$SLURM_JOB_NAME
mkdir -p "$CKPT_DIR"

# 신호를 받으면: 학습 프로세스에 저장 신호를 보내고 끝나길 기다린 뒤 다시 큐에 넣음
on_signal() {
    echo "signal received, saving and requeueing"
    kill -USR1 "$PID" 2>/dev/null || true
    wait "$PID" || true
    scontrol requeue "$SLURM_JOB_ID" || true
}
trap on_signal USR1 TERM

echo "Restart count: ${SLURM_RESTART_COUNT:-0}"
python train.py --ckpt-dir "$CKPT_DIR" --resume auto &
PID=$!
wait "$PID"
```

학습 코드 쪽에서 할 일:

- 일정 스텝마다 `$CKPT_DIR`에 저장합니다. 임시 파일에 쓴 뒤 이름을 바꾸면 저장 도중 끊겨도 마지막 체크포인트가 깨지지 않습니다.
- 시작할 때 `$CKPT_DIR`에 체크포인트가 있으면 불러와서 이어갑니다.
- `SIGUSR1`이나 `SIGTERM`을 받으면 즉시 체크포인트를 저장하고 종료합니다. 선점되면 <!-- BEGIN GENERATED: slurm:sigkill_after_seconds -->240<!-- END GENERATED: slurm:sigkill_after_seconds -->초 안에
  저장이 끝나야 합니다.
- 막 시작한 잡도 선점될 수 있으니 첫 체크포인트는 일찍 저장하세요.
- 다시 큐에 들어간 잡은 **같은 스크립트를 처음부터** 다시 실행합니다. 두 번 실행돼도 결과가 같도록 짜 주세요. 이미 끝난
  단계는 건너뛰고, 결과 파일을 덮어쓰거나 같은 결과를 두 번 쌓지 않게 합니다(예: 출력 파일이 있으면 그 단계를 건너뛰기).
- 정상적으로 끝난 것을 확인하기 전에는 중간 결과와 체크포인트를 지우지 마세요.

!!! note
    `trap`이 동작하려면 학습 프로세스를 `&`로 띄우고 `wait`해야 합니다. 그래야 배치 셸이 신호를 받아 처리할 수 있습니다.
    <!-- BEGIN GENERATED: slurm:preempt_signal:signal -->`--signal`로 정한 신호는 시간 만료가 다가올 때와 선점될 때 모두 옵니다. 선점 때는 `SIGTERM` 대신 그 신호가 곧바로 옵니다.<!-- END GENERATED: slurm:preempt_signal:signal -->

## 컨테이너 잡 { #container }

Docker/NGC 이미지를 Slurm 잡에서 바로 실행합니다. 자세한 내용은 [컨테이너](containers.md)를 보세요.

```bash
#!/bin/bash
#SBATCH --job-name=ctr-train
#SBATCH --gres=gpu:h100:4
#SBATCH --time=1-00:00:00
#SBATCH --output=logs/%x-%j.out

srun --container-image=nvcr.io#nvidia/pytorch:<태그> \
     --container-mounts=$HOME:$HOME,/data/$USER:/data/$USER \
     --container-workdir=$PWD \
     torchrun --standalone --nproc_per_node=4 train_ddp.py
```

## Jupyter { #jupyter }

Jupyter는 CPU 잡으로 띄우고, 내 PC에서 SSH 포트 포워딩으로 엽니다.

```bash
#!/bin/bash
#SBATCH --job-name=jupyter
#SBATCH --cpus-per-task=8
#SBATCH --time=8:00:00
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
umask 077                                  # 토큰이 적히는 파일은 나만 읽게
PORT=$((20000 + SLURM_JOB_ID % 10000))     # 다른 사람과 겹치지 않게 잡마다 다른 포트
echo "node=$(hostname -s) port=$PORT"
jupyter lab --no-browser --ip=127.0.0.1 --port="$PORT" --ServerApp.port_retries=0
```

1. `mkdir -p logs && chmod 700 logs && sbatch jupyter.sh`로 제출합니다.
2. 로그 파일에서 노드 이름, 포트, 토큰이 든 주소(`http://127.0.0.1:21234/lab?token=...` 같은 줄)를 확인합니다.
3. **내 PC에서** 아래의 `21234` 두 곳을 2번에서 본 포트로 바꿔 실행한 채로 두고, 2번의 주소를 브라우저로 엽니다. `bioai`는 [접속하기](../start/connect.md#ssh-key)에서 정한 이름입니다.

```bash
ssh -N -J bioai -L 21234:127.0.0.1:21234 <아이디>@<노드 이름>
```

- **`--ip=127.0.0.1`을 바꾸지 마세요.** `0.0.0.0`으로 열면 클러스터의 다른 사용자도 그 포트에 접속할 수 있습니다.
- **토큰이나 비밀번호를 끄지 마세요.** 같은 노드에서 잡을 돌리는 다른 사용자는 `127.0.0.1`로 연 포트에도 접속할 수 있어서,
  토큰이 유일한 잠금입니다. 토큰이 든 주소를 다른 사람에게 보내지 마세요.
- 다 쓰면 `scancel <JOBID>`로 끝내세요.
- GPU가 필요한 계산은 노트북을 띄워 두지 말고 스크립트로 바꿔 `sbatch`로 내세요. 입력을 기다리며 GPU를 놀리는 잡은
  [금지](../policy/rules.md#jobs)입니다. 노트북 그대로 실행하려면 잡 안에서 `jupyter nbconvert --to notebook --execute`를 씁니다.

## 실행 환경 준비 { #environment }

배치 스크립트 안에서 환경을 준비하는 패턴입니다. 로그인 노드에서 활성화한 환경에 기대지 말고 **항상 스크립트 안에서** 준비하세요.

```bash
# (A) uv 프로젝트 (권장): 활성화 없이 프로젝트 환경으로 실행
cd ~/myproject
uv run python train.py

# (B) 모듈 (module avail 로 사용 가능 버전 확인)
module load cuda/<버전>
```

자세한 내용은 [소프트웨어 모듈](modules.md)을 보세요.

### 실행 환경 묶어서 쓰기

가상환경은 작은 파일 수천 개로 이루어져 있습니다. 잡마다 이 파일들을 공유 스토리지에서 읽으면 파일 서버에 부담이 됩니다.
그러니 한 번 만들어 **파일 하나로 묶어** 두고, 잡이 시작할 때 그 잡의 `/tmp`에 풀어서 쓰세요.

uv 가상환경은 만들 때의 경로를 안에 적어 둡니다. 다른 경로에 풀어서 쓰려면 `--relocatable`로 만드세요.

```bash
# 로그인 노드에서 한 번 (프로젝트에 uv.lock 이 있을 때)
cd ~/myproject
uv venv --relocatable .venv
uv sync --frozen
tar -I "zstd -T$(nproc)" -cf ~/myproject-venv.tar.zst .venv
```

```bash
# 잡 스크립트 안에서 (/tmp 는 잡마다 따로 있고 잡이 끝나면 지워집니다)
tar --zstd -xf ~/myproject-venv.tar.zst -C /tmp
source /tmp/.venv/bin/activate
python train.py
```

- 묶을 때는 gzip 대신 zstd를 씁니다. 압축하고 푸는 속도가 훨씬 빨라서, 잡이 시작할 때 기다리는 시간이 줄어듭니다.
- 의존성을 바꿨으면 다시 `uv sync --frozen` 하고 묶습니다.
- 컨테이너 이미지(`.sqsh`, 파일 하나)도 같은 효과입니다. -> [컨테이너 잡](#container)

<!-- BEGIN GENERATED: threads:section -->
## CPU 스레드 수와 빌드 병렬 수

많은 라이브러리와 빌드 도구는 노드에 달린 CPU 수만큼 스레드나 병렬 작업을 띄웁니다. 로그인 노드나 잡이 받은 CPU는 그보다 적어서, 그대로 두면 받은 CPU를 넘겨 오히려 느려집니다. 그래서 클러스터가 아래 변수를 받은 CPU에 맞게 정해 둡니다.

- **계산 스레드**: 로그인 노드에서는 쓸 수 있는 CPU 수, 잡 안에서는 태스크 하나의 몫입니다. 몫은 `--cpus-per-task`이고, 그것이 없으면 그 노드에서 받은 CPU를 태스크 수나 GPU 수로 나눈 값입니다.
- **빌드 병렬 수**: 로그인 노드에서는 쓸 수 있는 CPU 수, 잡 안에서는 그 노드에서 잡이 받은 CPU 수입니다.

직접 정한 값과 명령줄의 `make -j`가 우선합니다. 줄이고 싶을 때만 직접 정하세요(예: `export OMP_NUM_THREADS=4`). 늘리면 받은 CPU를 넘겨 느려집니다.

| 변수 | 종류 | 값 |
|---|---|---|
| `OMP_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `MKL_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `OPENBLAS_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `BLIS_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `NUMEXPR_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `NUMEXPR_MAX_THREADS` | 계산 스레드 | CPU 수 |
| `NUMBA_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `RAYON_NUM_THREADS` | 계산 스레드 | CPU 수 |
| `POLARS_MAX_THREADS` | 계산 스레드 | CPU 수 |
| `TF_NUM_INTRAOP_THREADS` | 계산 스레드 | CPU 수 |
| `GOMAXPROCS` | 계산 스레드 | CPU 수 |
| `PYTHON_CPU_COUNT` | 계산 스레드 | CPU 수 |
| `MAX_JOBS` | 빌드 병렬 수 | CPU 수 |
| `NVCC_THREADS` | 빌드 병렬 수 | `1` |
| `CMAKE_BUILD_PARALLEL_LEVEL` | 빌드 병렬 수 | CPU 수 |
| `CARGO_BUILD_JOBS` | 빌드 병렬 수 | CPU 수 |
| `UV_CONCURRENT_BUILDS` | 빌드 병렬 수 | CPU 수 |
| `MAKEFLAGS` | 빌드 병렬 수 | `-j` + CPU 수 |
<!-- END GENERATED: threads:section -->

## 자주 쓰는 `#SBATCH` 옵션

| 옵션 | 의미 | 권장 |
|---|---|---|
| `--job-name=` | 잡 이름 | 알아보기 쉬운 이름 |
| `--gres=gpu:TYPE:N` | 노드당 GPU 종류와 수 | 파티션이 받는 수 (파티션은 이것으로 정해짐) |
| `--qos=high` | 밀려나지 않는 GPU 잡 | 꼭 필요할 때만 (한 사람에 하나) |
| `--time=D-HH:MM:SS` | 최대 실행 시간 | 필요한 만큼만 (CPU 잡은 이것으로 QoS가 정해짐) |
| `--cpus-per-task=` | 태스크당 CPU | CPU 잡만, 필요한 만큼 (메모리는 CPU 수에 맞춰 붙음) |
| `--output=` / `--error=` | 로그 파일 | `logs/%x-%j.out` 패턴 |
| `--array=A-B%C` | 배열 잡(동시 C개) | 스윕에 유용 |
| `--dependency=` | 잡 의존성 | 파이프라인에 유용 |
| `--requeue`, `--signal=` | 재시작, 종료 전 신호 | 긴 잡, 선점 대비 |

전체 옵션과 환경 변수는 [Slurm 레퍼런스](../reference/slurm.md#options)를 보세요.
잡이 시작되지 않거나 실패하면 [문제 해결](troubleshooting.md)을 확인하세요.
