# 첫 잡 제출하기

CPU 잡과 GPU 잡을 `sbatch`로 제출하고 결과를 확인하는 방법입니다.

모든 계산은 `sbatch`로 제출하는 배치 잡으로 실행합니다. 대화형 잡(`salloc`, 로그인 노드에서 직접 실행하는 `srun`)은
제출할 때 거부됩니다. -> [잡 제출 규칙](../policy/rules.md#jobs)

!!! note "시작하기 전에"
    아직 로그인하지 않았다면 [접속하기](connect.md)를 먼저 보세요.
    AI 에이전트에게 잡 제출을 맡기려면 먼저 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)을 넣어야 합니다.

## 1. 자원 현황 보기

```bash
sq      # 큐에 있는 잡, 파티션별로 남은 CPU, 메모리, GPU
qos     # 내가 쓸 수 있는 QoS와 한도
```

파티션, QoS, 계정은 클러스터가 잡에 맞게 정해 주므로 보통은 지정하지 않아도 됩니다.
파티션별 노드와 최대 실행 시간은 [파티션](../reference/slurm.md#partitions), QoS별 우선순위와 선점 관계는 [QoS](../reference/slurm.md#qos)를 참고하세요.

## 2. CPU 잡

아래 내용으로 `align.sh` 파일을 만드세요.

```bash
#!/bin/bash
#SBATCH --job-name=align
#SBATCH --cpus-per-task=8
#SBATCH --time=1-00:00:00
#SBATCH --output=%x-%j.out

srun python align.py --threads "$SLURM_CPUS_PER_TASK"
```

- **파티션**: 지정하지 않으면 `cpu`로 정해집니다.
- **QoS**: `--time`에 따라 자동으로 정해집니다. <!-- BEGIN GENERATED: qos:by-time -->하루 이하는 `short`, 7일 이하는 `medium`, 7일 초과는 `long`<!-- END GENERATED: qos:by-time -->입니다.
  실행 시간이 짧은 QoS일수록 잡이 먼저 시작하고, 더 긴 QoS의 잡을 선점할 수 있습니다. -> [QoS](../reference/slurm.md#qos)
- **`--time`**: 지정하지 않으면 최대 실행 시간은 <!-- BEGIN GENERATED: slurm:default_time_seconds:span -->12시간<!-- END GENERATED: slurm:default_time_seconds:span -->이고 QoS는 `short`입니다. 실제 걸리는 시간에 가깝게 지정할수록 빨리 시작합니다.
- **메모리**: CPU 수에 비례해 자동으로 할당되며, `--mem`과 `--mem-per-cpu`는 지정할 수 없습니다. 메모리가 더 필요하면 CPU를 더 요청하세요.

## 3. GPU 잡 { #gpu }

GPU 종류와 수만 지정하면 파티션은 자동으로 정해집니다. 노드당 GPU 수는 파티션별로 아래에 있는 수만 요청할 수 있습니다.

<!-- BEGIN GENERATED: policy:gpus_by_partition -->
- `h100x8`: 8
- `h100x4`: 4
- `h200`: 4, 8
<!-- END GENERATED: policy:gpus_by_partition -->

```bash
#!/bin/bash
#SBATCH --job-name=train
#SBATCH --gres=gpu:h100:4
#SBATCH --time=1-00:00:00
#SBATCH --output=%x-%j.out

nvidia-smi
srun python train.py
```

- **GPU 수**: 위에 없는 수를 요청하면 제출이 거부되고 이유가 화면에 나옵니다.
- **GPU 종류**: 지정하지 않으면 `h100`입니다. H200을 쓰려면 `--gres=gpu:h200:8`처럼 지정하세요.
- **QoS**: 지정하지 않으면 `low`입니다. 자원이 비어 있으면 바로 시작하지만 `high`나 `steinegger` 잡에 선점될 수 있습니다.
  선점되면 안 되는 잡은 `--qos=high`로 제출하세요. `high` 잡은 사용자당 동시에 1개만 실행됩니다. -> [QoS](../reference/slurm.md#qos)
- **CPU와 메모리**: GPU 수에 비례해 자동으로 할당됩니다. `--mem`, `--mem-per-cpu`, `--mem-per-gpu`는 지정할 수 없고,
  `--cpus-per-task`와 `--cpus-per-gpu`는 지정해도 무시됩니다.
- **태스크**: GPU 수 이하로만 지정할 수 있습니다.

## 4. GPU 노드에서 CPU만 쓰는 잡 { #cpu-on-gpu }

GPU 노드에도 CPU만 쓰는 잡을 제출할 수 있습니다.
<!-- BEGIN GENERATED: policy:cpu_jobs_on_gpu_nodes -->
GPU를 요청하지 않은 잡(CPU 잡)은 GPU 노드 한 대에서 CPU를 최대 **16개**까지 쓸 수 있습니다. 그 노드의 CPU 잡이 모두 함께 쓰는 수이며, 나머지 CPU는 GPU 잡의 몫입니다. 더 많이 요청하면 제출이 거부되고, 그 노드에서 요청할 수 있는 수가 화면에 표시됩니다.
<!-- END GENERATED: policy:cpu_jobs_on_gpu_nodes -->
QoS는 `low`이므로 `high`나 `steinegger` 잡에 선점될 수 있습니다.

```bash
sbatch --partition=h100x4 --cpus-per-task=16 --time=2:00:00 prep.sh
```

## 5. 제출과 확인

```bash
sbatch train.sh                # 제출: "Submitted batch job <JOBID>"
squeue --me                    # 내 잡 상태 (PD: 대기, R: 실행 중)
tail -f train-<JOBID>.out      # 로그 실시간 보기
scancel <JOBID>                # 취소
```

- 잡 스크립트 안에서 쓰는 `srun`은 그 잡의 자원으로 실행되므로 괜찮습니다.
- 디버깅할 때도 짧은 배치 잡을 제출하세요. `--output` 파일을 `tail -f`로 열어 두면 출력을 바로 볼 수 있습니다.
- 실행 중인 잡의 상태를 노드에서 직접 보려면 `ssh <노드 이름>`으로 접속하세요. -> [컴퓨팅 노드 접속](connect.md#compute-nodes)

## 다음 단계

1. [Slurm 기초](slurm-basics.md): 개념, 용어, 자주 쓰는 명령
2. [잡 레시피](../guide/job-recipes.md): 복사해서 쓰는 배치 스크립트 모음
3. [컨테이너](../guide/containers.md): Docker 이미지를 Slurm 잡에서 실행
