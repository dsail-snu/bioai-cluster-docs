# 첫 잡 제출하기

모든 계산은 `sbatch`로 제출하는 배치 잡으로 합니다. 대화형 잡(`salloc`, 로그인 노드에서 바로 실행하는 `srun`)은
제출할 때 거부됩니다([사용 규정](../policy/rules.md#jobs)).

!!! note "시작 전에"
    로그인까지 끝난 상태여야 합니다. 아직이면 [접속하기](connect.md)를 먼저 보세요.
    AI 에이전트로 잡을 제출하려면 그 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)을 반드시 넣어야 합니다.

## 1. 자원 현황 보기

```bash
sq      # 내 잡, 파티션별로 남은 CPU, 메모리, GPU
qos     # 내가 쓸 수 있는 QoS와 한도
```

파티션마다 쓰는 노드, 최대 실행 시간, 다른 잡에 밀려날 수 있는지는 [파티션](../reference/slurm.md#partitions)에 정리해 두었습니다.

## 2. CPU 잡

`align.sh` 파일을 만듭니다.

```bash
#!/bin/bash
#SBATCH --job-name=align
#SBATCH --cpus-per-task=8
#SBATCH --time=1-00:00:00
#SBATCH --output=%x-%j.out

srun python align.py --threads "$SLURM_CPUS_PER_TASK"
```

파티션을 적지 않으면 기본 CPU 파티션으로 갑니다. `--time`을 적지 않으면 <!-- BEGIN GENERATED: slurm:default_time_seconds:span -->12시간<!-- END GENERATED: slurm:default_time_seconds:span -->이 한도입니다.
메모리는 CPU 하나에 정해진 양이 기본으로 붙습니다. 더 필요하면 `--mem`(노드당)이나 `--mem-per-cpu`로 적어 주세요.

## 3. GPU 잡 { #gpu }

GPU 잡은 `--account=gpu`로 제출하고, 파티션마다 정해진 GPU 수로만 받습니다.

<!-- BEGIN GENERATED: policy:gpus_by_partition -->
- `gpu-4farm`: 4
- `gpu-4farm-bf`: 4
- `gpu-8farm`: 8
- `gpu-8farm-bf`: 8
<!-- END GENERATED: policy:gpus_by_partition -->

```bash
#!/bin/bash
#SBATCH --job-name=train
#SBATCH --partition=gpu-4farm
#SBATCH --account=gpu
#SBATCH --gpus-per-node=4
#SBATCH --time=1-00:00:00
#SBATCH --output=%x-%j.out

nvidia-smi
srun python train.py
```

- 다른 수를 요청하면 제출할 때 바로 거절되고, 이유가 화면에 나옵니다.
- GPU 하나에 CPU와 메모리가 기본으로 붙습니다. CPU를 더 쓰려면 `--cpus-per-task`로 적어 주세요.
  GPU 하나에 CPU는 최대 <!-- BEGIN GENERATED: policy:max_cpus_per_gpu -->26<!-- END GENERATED: policy:max_cpus_per_gpu -->개입니다.
- `--cpus-per-gpu`는 이 클러스터에서 코어 단위로 셉니다. 1을 적으면 CPU 2개입니다.
- 이름 끝이 `-bf`인 파티션은 같은 노드를 쓰는 다른 파티션의 잡에 밀려날 수 있는 대신, 비어 있으면 바로 시작합니다.
  -> [선점](../reference/slurm.md#preemption)

## 4. GPU 노드에서 CPU만 쓰는 잡

GPU 노드에도 GPU 없이 CPU만 쓰는 잡을 낼 수 있습니다. 각 GPU 몫으로 묶인 CPU는 쓸 수 없고, 남은 몇 개만
쓸 수 있습니다. 아래 예시가 한 노드에서 받을 수 있는 가장 큰 크기입니다.

```bash
sbatch --partition=gpu-4farm --account=gpu --cpus-per-task=16 --time=2:00:00 prep.sh
```

## 5. 제출과 확인

```bash
sbatch train.sh                # 제출: "Submitted batch job <JOBID>"
squeue --me                    # 내 잡 상태 (PD: 대기, R: 실행 중)
tail -f train-<JOBID>.out      # 로그를 실시간으로 보기
scancel <JOBID>                # 취소
```

- 잡 스크립트 안의 `srun`은 그 잡의 자원 안에서 돌므로 괜찮습니다.
- 디버깅도 짧은 배치 잡으로 해 주세요. 출력은 `--output` 파일에서 바로 볼 수 있습니다(`tail -f`).
- 실행 중인 잡의 노드에 들어가 상태를 보려면 `ssh <노드 이름>`으로 접속합니다. -> [컴퓨팅 노드 접속](connect.md#compute-nodes)

## 다음 단계

1. [Slurm 기초](slurm-basics.md): 개념, 용어, 자주 쓰는 명령
2. [잡 레시피](../guide/job-recipes.md): 복사해서 쓰는 배치 스크립트 모음
3. [컨테이너](../guide/containers.md): Docker 이미지를 Slurm 잡에서 실행
