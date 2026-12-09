# 첫 잡 제출하기

모든 계산은 `sbatch`로 제출하는 배치 잡으로 합니다. 대화형 잡(`salloc`, 로그인 노드에서 바로 실행하는 `srun`)은
쓰지 않습니다([사용 규정](../policy/rules.md#jobs)).

## 잡 스크립트

```bash
#!/bin/bash
#SBATCH --job-name=train
#SBATCH --gpus=1
#SBATCH --cpus-per-task=8
#SBATCH --time=1-00:00:00
#SBATCH --output=%x-%j.out

srun python train.py
```

```bash
sbatch train.sh        # 제출: 잡 ID가 나옵니다
squeue --me            # 내 잡
scancel <JOBID>        # 취소
```

- GPU는 필요한 만큼만 요청해 주세요. GPU 1장으로 도는 실험이면 1장만 요청합니다.
- 잡 스크립트 안의 `srun`은 그 잡의 자원 안에서 돌므로 괜찮습니다.
- 디버깅도 짧은 배치 잡으로 해 주세요. 출력은 `--output` 파일에서 바로 볼 수 있습니다(`tail -f`).
