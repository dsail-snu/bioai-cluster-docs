# 컨테이너

컨테이너는 Singularity로 실행합니다. 이 클러스터의 Singularity는 setuid 없이(비특권 모드) 동작하므로,
이미지는 SIF 파일로 만들어 쓰고, 실행은 잡 안에서 합니다.

## 이미지 받기

```bash
singularity pull pytorch.sif docker://nvcr.io/nvidia/pytorch:<태그>
```

## 잡에서 실행하기

```bash
#!/bin/bash
#SBATCH --gpus=1
#SBATCH --time=1-00:00:00

singularity exec --nv pytorch.sif python train.py
```

- `--nv`는 잡이 받은 GPU를 컨테이너 안에서 보이게 합니다.
- 컴퓨팅 노드에서 잡 밖으로 컨테이너를 실행하지 않습니다([사용 규정](../policy/rules.md#containers)).
- 이미지를 새로 만들어야 하면 `singularity build --fakeroot`를 써 주세요.
