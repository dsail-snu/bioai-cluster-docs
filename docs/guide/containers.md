# 컨테이너

Docker/NGC 이미지를 **Slurm 잡 안에서** 실행하는 방법입니다. 여러 사람이 함께 쓰는 클러스터라서, Docker 대신
root 권한 없이 동작하는 아래 도구를 제공합니다.

| 도구 | 역할 |
|---|---|
| Enroot | root 권한 없이 동작하는 컨테이너 런타임 |
| Pyxis | `srun`으로 Enroot 컨테이너를 실행하는 Slurm 플러그인(`--container-image`) |
| Apptainer (Singularity) | SIF 이미지 파일을 실행하는 컨테이너 런타임. `singularity` 명령으로도 실행 가능 |
| Podman | root 권한 없이 Dockerfile로 이미지를 빌드하는 도구. 컴퓨팅 노드의 잡 안에서만 사용 |

Docker/NGC 이미지를 실행할 때는 **Enroot와 Pyxis**가 가장 간단합니다. 이미 쓰던 SIF 파일이 있다면 **Apptainer**를 쓰세요.

!!! warning "컨테이너는 Slurm 잡 안에서만 실행하세요"
    컴퓨팅 노드의 잡 밖에서 실행한 컨테이너는 자동으로 삭제됩니다. -> [규정](../policy/rules.md#containers)

## 가장 쉬운 방법: `--container-image`

잡 스크립트의 `srun`에 `--container-image`를 붙이면 Slurm이 이미지를 내려받아 컨테이너 안에서 명령을 실행합니다.

```bash
#!/bin/bash
#SBATCH --job-name=ctr-train
#SBATCH --gres=gpu:h100:4
#SBATCH --time=1-00:00:00
#SBATCH --output=logs/%x-%j.out

srun --container-image=nvcr.io#nvidia/pytorch:<태그> \
     --container-mounts=$HOME:$HOME,/data/$USER:/data/$USER \
     --container-workdir=$PWD \
     python train.py
```

- `<태그>`는 [NGC 카탈로그](https://catalog.ngc.nvidia.com/)에서 확인하세요.
- 컨테이너 안에서는 잡이 할당받은 GPU만 보입니다.

### 이미지 주소 형식

Enroot의 이미지 주소는 `<레지스트리>#<이미지>:<태그>` 형식입니다. 레지스트리 뒤에는 `/`가 아니라 `#`을 씁니다.

| 출처 | 예시 |
|---|---|
| NGC | `nvcr.io#nvidia/pytorch:<태그>` |
| Docker Hub | `pytorch/pytorch:<태그>` 또는 `docker.io#pytorch/pytorch:<태그>` |
| 저장해 둔 파일 | `$HOME/images/pytorch.sqsh` (절대 경로만 가능. `--container-image=~/...`의 `~`는 인식 불가) |

### 자주 쓰는 Pyxis 옵션

| 옵션 | 설명 |
|---|---|
| `--container-image=` | 이미지 주소 또는 `.sqsh` 파일 경로 |
| `--container-mounts=SRC:DST[,SRC2:DST2]` | 호스트 경로를 컨테이너에 마운트. `:ro`를 붙이면 읽기 전용 |
| `--container-workdir=` | 컨테이너 안의 작업 디렉터리 |
| `--container-name=NAME` | 컨테이너 이름 지정. 같은 잡의 다음 step에서 재사용 가능 |
| `--container-save=PATH.sqsh` | 컨테이너 상태를 squashfs 파일로 저장 |
| `--container-mount-home` / `--no-container-mount-home` | 홈 자동 마운트 여부 |
| `--container-entrypoint` / `--no-container-entrypoint` | 이미지의 ENTRYPOINT 실행 여부 |
| `--container-writable` / `--container-readonly` | 컨테이너 파일시스템 쓰기 가능 여부 |

### 마운트

컨테이너 안에서는 마운트한 경로만 보입니다. 코드와 데이터가 있는 경로를 모두 마운트하세요.

```bash
--container-mounts=$HOME:$HOME                                  # 홈
--container-mounts=/data/$USER:/data/$USER                      # 대용량 데이터
--container-mounts=/data/$USER/ref:/ref:ro                      # 읽기 전용, 다른 경로로
--container-mounts=$HOME:$HOME,/data/$USER:/data/$USER          # 여러 개는 쉼표로
```

## 이미지 저장해 두고 재사용하기

잡마다 이미지를 새로 내려받으면 시작이 늦어집니다. `.sqsh` 파일로 저장해 두고 재사용하세요.

### 방법 1: Enroot로 import

```bash
mkdir -p ~/images && cd ~/images
enroot import -o pytorch.sqsh docker://nvcr.io#nvidia/pytorch:<태그>
```

저장한 뒤에는 `--container-image`에 이미지 주소 대신 파일 경로를 적습니다.

```bash
srun --container-image=$HOME/images/pytorch.sqsh python train.py
```

내려받는 동안 `/tmp`에 임시 파일이 쌓입니다. 이미지가 커서 [로그인 노드 한도](../policy/rules.md#login)를 초과하면 CPU 잡 안에서 실행하세요.

### 방법 2: 패키지를 설치한 뒤 `--container-save`

베이스 이미지에 패키지를 추가로 설치해 저장하는 방법입니다. GPU가 필요 없는 작업이니 CPU 잡으로 제출하세요.

```bash
#!/bin/bash
#SBATCH --job-name=ctr-build
#SBATCH --cpus-per-task=8
#SBATCH --time=01:00:00
#SBATCH --output=logs/%x-%j.out

srun --container-image=nvcr.io#nvidia/pytorch:<태그> \
     --container-save=$HOME/images/my-pytorch.sqsh \
     pip install --no-cache-dir -r requirements.txt
```

### 방법 3: Podman으로 이미지 빌드 { #podman-build }

Dockerfile로 이미지를 직접 빌드하는 방법입니다. Podman은 컴퓨팅 노드에만 있으니, CPU 잡 안에서 빌드한 뒤 `.sqsh` 파일로 변환하세요.

```bash
#!/bin/bash
#SBATCH --job-name=podman-build
#SBATCH --cpus-per-task=8
#SBATCH --time=01:00:00
#SBATCH --output=logs/%x-%j.out

set -euo pipefail
cd ~/myimage                        # Dockerfile이 있는 디렉터리
podman build -t localhost/myimage:1 .
mkdir -p ~/images
enroot import -o ~/images/myimage.sqsh podman://localhost/myimage:1
```

컨테이너와 볼륨은 잡마다 따로이고, 잡이 끝나면 삭제됩니다. 이미지와 빌드 캐시는 그 노드에 남아 다음 잡에서 다시 쓸 수 있습니다.

### 노드 로컬 캐시

Enroot 캐시와 압축을 푼 이미지는 공유 스토리지가 아니라 각 노드의 로컬 디스크에 사용자별로 저장됩니다.
잡이 끝난 뒤 삭제될 수 있으니, 계속 쓸 이미지는 **`.sqsh` 파일로 `/home`이나 `/data`에** 저장해 두세요.

## Apptainer와 Singularity { #apptainer }

이미지는 로그인 노드에서 SIF 파일로 내려받고, 실행은 잡 안에서 하세요. 큰 이미지는 내려받을 때도 CPU 잡을 쓰세요.

```bash
apptainer pull pytorch.sif docker://nvcr.io/nvidia/pytorch:<태그>
```

```bash
#!/bin/bash
#SBATCH --job-name=sif-train
#SBATCH --gres=gpu:h100:4
#SBATCH --time=1-00:00:00
#SBATCH --output=logs/%x-%j.out

apptainer exec --nv pytorch.sif python train.py
```

- 컨테이너 안에서 GPU를 쓰려면 `--nv`를 붙이세요.
- 이미지를 새로 빌드할 때는 CPU 잡 안에서 `apptainer build --fakeroot`를 실행하세요.
- 잡 안에서는 Apptainer 캐시(`APPTAINER_CACHEDIR`)가 잡의 `/tmp`에 저장됩니다. -> [환경 변수](storage.md#environment)

## 비공개 레지스트리 인증 { #registry-auth }

비공개 레지스트리와 NGC의 일부 이미지는 인증해야 내려받을 수 있습니다. Enroot의 인증 정보는 `~/.config/enroot/.credentials` 파일에
netrc 형식으로 저장하세요.

```bash
mkdir -p ~/.config/enroot
touch ~/.config/enroot/.credentials
chmod 600 ~/.config/enroot/.credentials     # 나만 읽을 수 있도록
```

파일에는 아래처럼 적고, 자리표시자를 내 값으로 바꾸세요.

```text
# NGC: 두 줄 모두 필요. login에는 $oauthtoken을 글자 그대로 입력
machine nvcr.io login $oauthtoken password <NGC API 키>
machine authn.nvidia.com login $oauthtoken password <NGC API 키>

# Docker Hub: 두 줄 모두 필요. 비밀번호 대신 액세스 토큰 권장
machine registry-1.docker.io login <Docker Hub 사용자명> password <Docker Hub 액세스 토큰>
machine auth.docker.io login <Docker Hub 사용자명> password <Docker Hub 액세스 토큰>
```

!!! danger "인증 정보 관리"
    - 파일 권한은 나만 읽을 수 있도록 `600`으로 설정하세요.
    - API 키와 토큰을 스크립트, 노트북, Git 저장소에 붙여 넣지 마세요.
    - 키가 노출되면 바로 레지스트리에서 폐기하고 새로 발급받으세요.

## 자주 막히는 부분

| 증상 | 해결 방법 |
|---|---|
| 컨테이너 안에서 GPU가 안 보임 | GPU를 요청했는지 확인(`--gres=gpu:h100:4`). Apptainer는 `--nv`도 확인 |
| 홈이 안 보임 | `--container-mounts=$HOME:$HOME` 또는 `--container-mount-home` 추가 |
| `/data`가 안 보임 | `--container-mounts=/data/$USER:/data/$USER` 추가 |
| 여러 노드를 쓰는 학습이 유난히 느림 | 이미지에 `rdma-core`(libibverbs)가 있어야 노드끼리 InfiniBand로 통신함. NGC 이미지에는 들어 있음. 없으면 이미지에 설치(Ubuntu: `apt-get install -y rdma-core`) |
| 이미지 내려받기가 느림 | `.sqsh`나 `.sif`로 저장한 뒤 재사용 |
| 내 명령 대신 다른 프로그램이 실행됨 | `--no-container-entrypoint`를 추가해 이미지의 ENTRYPOINT 끄기 |
| 인증 오류(401, unauthorized) | 파일 경로(`~/.config/enroot/.credentials`), `machine` 주소, 파일 권한(`600`) 확인 |

## 더 읽기

- Enroot: <https://github.com/NVIDIA/enroot>
- Pyxis: <https://github.com/NVIDIA/pyxis>
- Apptainer: <https://apptainer.org/docs/user/latest/>
- 컨테이너 잡 예시: [잡 레시피](job-recipes.md#container)
