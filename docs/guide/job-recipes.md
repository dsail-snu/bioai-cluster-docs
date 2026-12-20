# 잡 레시피

복사해서 바로 쓰는 `sbatch` 스크립트 모음입니다. 자리표시자만 내 값으로 바꿔 쓰세요.

!!! warning "공통 원칙"
    - **모든 잡**: `sbatch`로 제출하고 [잡 제출 규칙](../policy/rules.md#jobs)을 지키세요.
    - **GPU 잡**: GPU 종류와 수만 적으세요(`--gres=gpu:h100:4`). 파티션, QoS, 계정은 클러스터가 알아서 정합니다. -> [GPU 잡](../start/first-job.md#gpu)
    - **CPU 잡**: 필요한 CPU 수와 `--time`을 적으세요. 메모리는 CPU 수에 비례해 자동으로 할당됩니다.

| 확인할 값 | 명령 |
|---|---|
| 파티션과 남은 자원 | `sq` |
| 파티션별 최대 실행 시간 | [파티션](../reference/slurm.md#partitions) |
| 내 QoS와 한도 | `qos` |

자주 쓰는 잡은 로그인 노드의 `/sw/examples`에도 파일로 있습니다(CPU 잡, 배열 잡, GPU 잡, DDP 학습, 컨테이너, 체크포인트). 내 폴더로 복사한 뒤 내 작업에 맞게 수정하세요.

```bash
mkdir -p ~/jobs/logs && cd ~/jobs
cp /sw/examples/cpu.sbatch .
sbatch cpu.sbatch
```

## CPU 잡 { #cpu }

CPU만 쓰는 가장 기본적인 잡입니다.

```bash
#!/bin/bash
#SBATCH --job-name=preprocess
#SBATCH --cpus-per-task=16          # 필요한 만큼. 메모리는 CPU 수에 비례해 자동 할당
#SBATCH --time=12:00:00             # 필요한 만큼만. 짧을수록 빨리 시작
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
echo "Allocated CPUs: $SLURM_CPUS_PER_TASK on $(hostname)"
python preprocess.py --workers "$SLURM_CPUS_PER_TASK"
```

```bash
mkdir -p logs && sbatch preprocess.sh
```

- QoS는 `--time`으로 정해집니다. <!-- BEGIN GENERATED: qos:by-time -->하루 이하는 `short`, 7일 이하는 `medium`, 7일 초과는 `long`<!-- END GENERATED: qos:by-time -->이고, 짧은 잡일수록 먼저
  시작합니다. `medium`과 `long` 잡은 더 짧은 QoS의 잡에 선점될 수 있으니 체크포인트를 저장해 두세요. -> [QoS](../reference/slurm.md#qos)
- 여러 노드를 쓰는 MPI 잡은 `--nodes`와 `--ntasks-per-node`를 지정하고 `srun`으로 실행하세요. -> [MPI 잡](#mpi)

## 한 노드의 GPU 여러 장으로 DDP 학습 { #ddp }

한 노드에서 할당받은 GPU를 `torchrun`으로 모두 쓰는 예시입니다.

```bash
#!/bin/bash
#SBATCH --job-name=ddp
#SBATCH --gres=gpu:h100:4
#SBATCH --nodes=1
#SBATCH --time=1-00:00:00
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
export PYTHONUNBUFFERED=1           # print 출력을 로그에 바로 기록
nvidia-smi

torchrun --standalone --nproc_per_node="$SLURM_GPUS_ON_NODE" train_ddp.py
```

- CPU와 메모리는 GPU 수에 비례해 자동으로 할당됩니다. GPU 한 장당 데이터로더 워커 수는 `$SLURM_CPUS_ON_NODE`를 GPU 수로 나눈 값에 맞추세요.
- 노드의 GPU 8장을 모두 쓰려면 `--gres=gpu:h100:8`로 제출하세요. -> [GPU 잡](../start/first-job.md#gpu)

## 여러 노드의 GPU로 DDP 학습 { #ddp-multi-node }

한 노드의 GPU로 부족할 때만 쓰세요. 아래는 노드 2대에서 GPU를 4장씩, 모두 8장 쓰는 예시입니다.

```bash
#!/bin/bash
#SBATCH --job-name=ddp-2node
#SBATCH --gres=gpu:h100:4            # 노드당 GPU 수
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=1          # torchrun은 노드마다 하나, GPU별 프로세스는 torchrun이 실행
#SBATCH --time=1-00:00:00
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
cd ~/myproject
source .venv/bin/activate

MASTER_ADDR=$(scontrol show hostnames "$SLURM_JOB_NODELIST" | head -n 1)
MASTER_PORT=$((20000 + SLURM_JOB_ID % 10000))   # 겹치지 않도록 잡마다 다른 포트

srun torchrun \
    --nnodes="$SLURM_JOB_NUM_NODES" --nproc_per_node="$SLURM_GPUS_ON_NODE" \
    --rdzv_backend=c10d --rdzv_id="$SLURM_JOB_ID" \
    --rdzv_endpoint="$MASTER_ADDR:$MASTER_PORT" \
    train_ddp.py
```

- `srun`이 노드마다 `torchrun`을 하나씩 실행합니다. `srun`을 빼면 첫 노드에서만 실행되고, 나머지 노드를 기다리다가 실패합니다.
- 노드끼리는 자동으로 InfiniBand로 통신합니다. `NCCL_SOCKET_IFNAME`, `NCCL_IB_HCA` 같은 변수는 직접 설정하지 마세요.
- 할당받은 GPU를 모두 쓰고 있는지는 로그에 나오는 전체 프로세스 수(world size)로 확인하세요. 위 예시라면 8입니다.

## MPI 잡 { #mpi }

MPI 프로그램은 잡 안에서 `srun`으로 실행하세요. `mpirun`을 쓰지 않아도 Slurm이 노드마다 프로세스를 실행합니다.

```bash
#!/bin/bash
#SBATCH --job-name=mpi
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=32
#SBATCH --cpus-per-task=1
#SBATCH --time=06:00:00
#SBATCH --output=logs/%x-%j.out

module load gnu16/16.2.0 openmpi5/5.0.11   # 빌드할 때와 같은 모듈
srun --mpi=pmix ./my_mpi_program
```

모듈 사용법은 [소프트웨어 모듈](modules.md)을 참고하세요.

## 배열 잡 { #array }

샘플별 처리나 하이퍼파라미터 스윕처럼 같은 스크립트를 인자만 바꿔 여러 번 실행할 때 씁니다.
태스크는 각각 별도의 잡처럼 자원을 할당받습니다.

```bash
#!/bin/bash
#SBATCH --job-name=per-sample
#SBATCH --cpus-per-task=8
#SBATCH --array=0-99%20             # 0~99번 태스크, 동시에 최대 20개
#SBATCH --time=02:00:00             # 태스크당 최대 실행 시간
#SBATCH --output=logs/%x-%A_%a.out  # %A=배열 잡 ID, %a=태스크 인덱스

set -euo pipefail
SAMPLE=$(sed -n "$((SLURM_ARRAY_TASK_ID + 1))p" samples.txt)
echo "Task $SLURM_ARRAY_TASK_ID -> $SAMPLE"
python process.py "$SAMPLE"
```

- 다른 사람이 쓸 자원이 남도록 `%20`처럼 **동시 실행 수를 제한**하세요. 이 제한에 걸린 태스크의 대기 사유는 `JobArrayTaskLimit`입니다.
- 배열 번호는 0부터 1000까지 쓸 수 있습니다(최댓값은 `scontrol show config | grep MaxArraySize`로 확인한 값에서 1을 뺀 수).
- 제출 잡 수에는 태스크 하나가 잡 1개로 포함됩니다. 내 한도는 `usage submit`으로 확인하세요.

## 잡 의존성 { #dependency }

선행 잡이 끝난 뒤 다음 잡을 시작할 때 씁니다. 전처리, 학습, 평가를 차례로 실행하는 파이프라인에 알맞습니다.

```bash
PRE=$(sbatch --parsable preprocess.sh)
TRAIN=$(sbatch --parsable --dependency=afterok:$PRE train.sh)
sbatch --dependency=afterok:$TRAIN eval.sh
```

| 조건 | 의미 |
|---|---|
| `afterok:<JOBID>` | 선행 잡이 성공(종료 코드 0)하면 시작 |
| `afternotok:<JOBID>` | 선행 잡이 실패하면 시작 |
| `afterany:<JOBID>` | 성공하든 실패하든 선행 잡이 끝나면 시작 |
| `after:<JOBID>` | 선행 잡이 시작된 뒤 시작 |
| `singleton` | 이름이 같은 내 잡을 한 번에 1개씩만 실행 |

- 선행 잡이 여러 개면 `afterok:<JOBID1>:<JOBID2>`처럼 콜론으로 이어 쓰세요.
- 선행 잡 실패 등으로 조건을 충족할 수 없으면 다음 잡은 자동으로 취소됩니다. 원인을 해결한 뒤 다시 제출하세요.

## 체크포인트와 재시작 { #checkpoint }

`low`, `medium`, `long` QoS의 잡은 [선점](../reference/slurm.md#preemption)되어 큐로 돌아갈 수 있고, 긴 학습은 실행 시간
한도를 넘기기도 합니다. 두 경우 모두 잡은 종료되기 전에 신호를 받습니다.

| 상황 | 신호 | 큐로 되돌리는 방법 |
|---|---|---|
| 선점 | <!-- BEGIN GENERATED: slurm:preempt_signal:cell -->`--signal`로 지정한 신호(없으면 `SIGTERM`) 즉시 전달, 유예 시간 뒤 종료<!-- END GENERATED: slurm:preempt_signal:cell --> | Slurm이 자동 처리 |
| 시간 만료 전 | `--signal`로 지정한 신호(아래 예시는 `USR1`) | 스크립트에서 `scontrol requeue` 실행 |

체크포인트를 주기적으로 저장하고, 재시작하면 마지막 체크포인트부터 이어서 학습하게 하세요.

```bash
#!/bin/bash
#SBATCH --job-name=long-train
#SBATCH --gres=gpu:h100:4
#SBATCH --time=1-00:00:00
#SBATCH --requeue                   # 선점이나 노드 장애 시 다시 큐로
#SBATCH --open-mode=append          # 재시작해도 로그 이어쓰기
#SBATCH --signal=B:USR1@300         # 종료 300초 전에 배치 셸로 USR1 전송
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
CKPT_DIR=/data/$USER/checkpoints/$SLURM_JOB_NAME
mkdir -p "$CKPT_DIR"

# 신호를 받으면 학습 프로세스에 저장 신호를 보내고, 종료를 기다린 뒤 다시 큐에 넣기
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

학습 코드는 이렇게 작성하세요.

- 일정 스텝마다 `$CKPT_DIR`에 저장합니다. 임시 파일에 먼저 쓰고 이름을 바꾸면, 저장하다가 중단되어도 마지막 체크포인트는 손상되지 않습니다.
- 첫 체크포인트는 일찍 저장합니다. 막 시작한 잡도 선점될 수 있습니다.
- 시작할 때 `$CKPT_DIR`에 체크포인트가 있으면 불러와 이어서 학습합니다.
- `SIGUSR1`이나 `SIGTERM`을 받으면 바로 체크포인트를 저장하고 종료합니다. 선점되면 <!-- BEGIN GENERATED: slurm:sigkill_after_seconds -->240<!-- END GENERATED: slurm:sigkill_after_seconds -->초 안에
  저장을 마쳐야 합니다.
- 다시 큐에 들어간 잡은 **같은 스크립트를 처음부터** 다시 실행합니다. 출력 파일이 이미 있는 단계는 건너뛰어,
  여러 번 실행해도 결과가 같게 합니다. 결과 파일을 덮어쓰거나 같은 결과를 중복해서 추가하면 안 됩니다.
- 중간 결과와 체크포인트는 잡이 정상 종료된 것을 확인한 뒤에 삭제합니다.

!!! note
    학습 프로세스를 `&`로 실행하고 `wait`로 기다려야 배치 셸이 신호를 받자마자 `trap`을 실행합니다.
    <!-- BEGIN GENERATED: slurm:preempt_signal:signal -->Slurm은 `--signal`로 지정한 신호를 시간이 만료되기 전에도, 잡이 선점될 때도 보냅니다. 선점될 때는 `SIGTERM` 대신 이 신호를 즉시 보냅니다.<!-- END GENERATED: slurm:preempt_signal:signal -->

## 컨테이너 잡 { #container }

Docker/NGC 이미지를 Slurm 잡에서 바로 실행하는 예시입니다. 자세한 내용은 [컨테이너](containers.md)를 참고하세요.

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

Jupyter는 CPU 잡으로 실행하고, 내 PC에서 SSH 포트 포워딩으로 접속하세요.

```bash
#!/bin/bash
#SBATCH --job-name=jupyter
#SBATCH --cpus-per-task=8
#SBATCH --time=8:00:00
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
umask 077                                  # 토큰이 기록되는 로그를 나만 읽도록
PORT=$((20000 + SLURM_JOB_ID % 10000))     # 겹치지 않도록 잡마다 다른 포트
echo "node=$(hostname -s) port=$PORT"
jupyter lab --no-browser --ip=127.0.0.1 --port="$PORT" --ServerApp.port_retries=0
```

1. `mkdir -p logs && chmod 700 logs && sbatch jupyter.sh`로 제출합니다.
2. 로그 파일에서 노드 이름, 포트, 토큰이 포함된 주소(예: `http://127.0.0.1:21234/lab?token=...`)를 확인합니다.
3. 아래 명령의 `21234` 두 곳을 2번에서 확인한 포트로 바꿔 **내 PC에서** 실행합니다. 그 창을 열어 둔 채 브라우저에서 2번의 주소를 엽니다. `bioai`는 [접속하기](../start/connect.md#ssh-key)에서 설정한 이름입니다.

```bash
ssh -N -J bioai -L 21234:127.0.0.1:21234 <아이디>@<노드 이름>
```

- **`--ip=127.0.0.1`을 바꾸지 마세요.** `0.0.0.0`으로 열면 클러스터의 다른 사용자도 접속할 수 있습니다.
- **토큰이나 비밀번호 인증을 끄지 마세요.** `127.0.0.1` 포트에는 같은 노드에서 잡을 실행하는 다른 사용자도 접속할 수 있어서,
  인증이 없으면 노트북이 그대로 노출됩니다. 토큰이 포함된 주소도 다른 사람에게 보내지 마세요.
- 다 쓴 뒤에는 `scancel <JOBID>`로 잡을 종료하세요.
- GPU가 필요한 계산은 스크립트로 바꿔 `sbatch`로 제출하세요. 입력을 기다리며 GPU를 점유하기만 하는 잡은
  [금지](../policy/rules.md#jobs)입니다. 노트북을 그대로 실행하고 싶으면 잡 안에서 `jupyter nbconvert --to notebook --execute`를 쓰세요.

## 실행 환경 준비 { #environment }

실행 환경은 **항상 잡 스크립트 안에서** 준비하세요. 로그인 노드에서 활성화한 환경에 의존하지 마세요.

```bash
# (A) uv 프로젝트 (권장): 활성화 없이 실행
cd ~/myproject
uv run python train.py

# (B) 모듈: 사용 가능한 버전은 module avail로 확인
module load cuda/<버전>
```

자세한 내용은 [소프트웨어 모듈](modules.md)을 참고하세요.

### 실행 환경 묶어서 쓰기

가상환경에는 작은 파일이 수천 개씩 들어 있어서, 잡마다 공유 스토리지에서 읽으면 파일 서버에 부담이 됩니다.
**파일 하나로 묶어** 두었다가, 잡을 시작할 때 잡의 `/tmp`에 풀어서 쓰세요.

uv 가상환경에는 만들 때의 경로가 기록됩니다. 다른 경로에 풀어서 쓰려면 `--relocatable`로 만드세요.

```bash
# 로그인 노드에서 한 번만 실행 (프로젝트에 uv.lock이 있을 때)
cd ~/myproject
uv venv --relocatable .venv
uv sync --frozen
tar -I "zstd -T$(nproc)" -cf ~/myproject-venv.tar.zst .venv
```

```bash
# 잡 스크립트 안에서 실행 (/tmp는 잡마다 따로 있고, 잡이 끝나면 삭제)
tar --zstd -xf ~/myproject-venv.tar.zst -C /tmp
source /tmp/.venv/bin/activate
python train.py
```

- gzip 대신 zstd로 압축하세요. 압축을 푸는 시간이 훨씬 짧습니다.
- 의존성을 바꾸면 `uv sync --frozen`을 다시 실행하고 새로 묶으세요.
- 컨테이너 이미지(`.sqsh`)도 파일 하나로 되어 있어 파일 서버에 부담이 적습니다. -> [컨테이너 잡](#container)

<!-- BEGIN GENERATED: threads:section -->
## CPU 스레드 수와 빌드 병렬 수

라이브러리와 빌드 도구는 할당받은 CPU 수와 관계없이 대개 노드 전체의 CPU 수만큼 스레드나 병렬 작업을 실행합니다. 할당받은 CPU 수보다 많이 실행하면 오히려 느려지므로, 클러스터가 아래 변수를 할당받은 CPU 수에 맞춰 설정해 둡니다.

- **계산 스레드**: 로그인 노드에서는 쓸 수 있는 CPU 수, 잡에서는 태스크당 CPU 수(`--cpus-per-task`)에 맞춥니다. `--cpus-per-task`를 지정하지 않은 잡에서는 그 노드에서 할당받은 CPU 수를 태스크 수나 GPU 수로 나눈 값을 씁니다.
- **빌드 병렬 수**: 로그인 노드에서는 쓸 수 있는 CPU 수, 잡에서는 그 노드에서 할당받은 CPU 수에 맞춥니다.

변수를 직접 설정하거나 명령줄에 `make -j`를 쓰면 그 값이 우선합니다. 값은 줄이고 싶을 때만 직접 설정하세요(예: `export OMP_NUM_THREADS=4`). 늘리면 할당받은 CPU 수를 초과해 느려집니다.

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
| `--gres=gpu:TYPE:N` | 노드당 GPU 종류와 수 | 파티션마다 정해진 수(이 값으로 파티션 결정) |
| `--qos=high` | 선점되지 않는 GPU 잡 | 꼭 필요할 때만(사용자당 동시 1개) |
| `--time=D-HH:MM:SS` | 최대 실행 시간 | 필요한 만큼만(CPU 잡은 이 값으로 QoS 결정) |
| `--cpus-per-task=` | 태스크당 CPU | CPU 잡에만, 필요한 만큼(메모리는 CPU 수에 비례) |
| `--output=` / `--error=` | 로그 파일 | `logs/%x-%j.out` 형식 |
| `--array=A-B%C` | 배열 잡(동시 C개) | 반복 실행, 스윕 |
| `--dependency=` | 잡 의존성 | 파이프라인 |
| `--requeue`, `--signal=` | 재시작, 종료 전 신호 | 긴 잡, 선점 대비 |

전체 옵션과 환경 변수는 [Slurm 레퍼런스](../reference/slurm.md#options)를 참고하세요.
잡이 시작되지 않거나 실패하면 [문제 해결](troubleshooting.md)을 확인하세요.
