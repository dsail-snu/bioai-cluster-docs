# 첫 잡 제출하기

모든 계산은 `sbatch`로 제출하는 배치 잡으로 합니다. 대화형 잡(`salloc`, 로그인 노드에서 바로 실행하는 `srun`)은
쓰지 않습니다([사용 규정](../policy/rules.md#jobs)).

## CPU 잡

```bash
#!/bin/bash
#SBATCH --job-name=align
#SBATCH --cpus-per-task=8
#SBATCH --time=1-00:00:00
#SBATCH --output=%x-%j.out

srun python align.py
```

파티션을 적지 않으면 기본 CPU 파티션으로 갑니다. `--time`을 적지 않으면 12시간이 한도입니다.

## GPU 잡 { #gpu }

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

srun python train.py
```

- 다른 수를 요청하면 제출할 때 바로 거절되고, 이유가 화면에 나옵니다.
- GPU 하나에 CPU와 메모리가 기본으로 붙습니다. CPU를 더 쓰려면 `--cpus-per-task`로 적어 주세요.
  GPU 하나에 CPU는 최대 <!-- BEGIN GENERATED: policy:max_cpus_per_gpu -->26<!-- END GENERATED: policy:max_cpus_per_gpu -->개입니다.
- `--cpus-per-gpu`는 이 클러스터에서 코어 단위로 셉니다. 1을 적으면 CPU 2개입니다.

## GPU 노드에서 CPU만 쓰는 잡

GPU 노드에도 GPU 없이 CPU만 쓰는 잡을 낼 수 있습니다. 각 GPU 몫으로 묶인 CPU는 쓸 수 없고, 남은 몇 개만
쓸 수 있습니다. 아래 예시가 한 노드에서 받을 수 있는 가장 큰 크기입니다.

```bash
sbatch --partition=gpu-4farm --account=gpu --cpus-per-task=16 --time=2:00:00 prep.sh
```

## 제출과 확인

```bash
sbatch train.sh        # 제출: 잡 ID가 나옵니다
squeue --me            # 내 잡
scancel <JOBID>        # 취소
```

- 잡 스크립트 안의 `srun`은 그 잡의 자원 안에서 돌므로 괜찮습니다.
- 디버깅도 짧은 배치 잡으로 해 주세요. 출력은 `--output` 파일에서 바로 볼 수 있습니다(`tail -f`).
