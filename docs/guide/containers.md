# 컨테이너

Docker/NGC 이미지를 **Slurm 잡 안에서** 실행하는 방법입니다. 컨테이너는 root 권한 없이 동작하는 도구로만 실행합니다.

| 도구 | 역할 |
|---|---|
| Enroot | root 권한 없이 동작하는 컨테이너 런타임 |
| Pyxis | Enroot를 `srun`에 붙여 주는 Slurm 플러그인 (`--container-image`) |
| Apptainer (Singularity) | SIF 이미지 파일 하나로 실행하는 컨테이너. `singularity` 명령도 같은 것입니다 |
| Podman | root 권한 없이 Dockerfile로 이미지를 만드는 도구 (컴퓨팅 노드의 잡 안에서) |

Slurm 잡에서 Docker/NGC 이미지를 돌릴 때는 **Enroot와 Pyxis**가 가장 간단합니다. SIF 파일을 이미 쓰고 있다면
**Apptainer**를 그대로 쓰셔도 됩니다.

!!! question "왜 Docker가 아닌가요?"
    여러 사람이 함께 쓰는 클러스터에서는 root 권한 없이 안전하게 컨테이너를 돌려야 합니다.
    Enroot, Apptainer, Podman은 모두 사용자 권한으로 동작합니다.

- 컨테이너는 Slurm 잡 안에서만 실행합니다. 잡 밖의 컨테이너는 자동으로 멈춥니다. -> [규정](../policy/rules.md#containers)

## 가장 쉬운 방법: `--container-image`

잡 스크립트 안의 `srun`에 `--container-image`를 붙이면 Slurm이 이미지를 받아 컨테이너 안에서 명령을 실행합니다.

```bash
#!/bin/bash
#SBATCH --job-name=ctr-train
#SBATCH --partition=gpu-4farm
#SBATCH --account=gpu
#SBATCH --gpus-per-node=4
#SBATCH --time=1-00:00:00
#SBATCH --output=logs/%x-%j.out

srun --container-image=nvcr.io#nvidia/pytorch:<태그> \
     --container-mounts=$HOME:$HOME,/data/$USER:/data/$USER \
     --container-workdir=$PWD \
     python train.py
```

- `<태그>`는 [NGC 카탈로그](https://catalog.ngc.nvidia.com/)에서 확인하세요.
- 잡이 받은 GPU만 컨테이너 안에서 보입니다.

### 이미지 주소 형식

Enroot 표기는 `<레지스트리>#<이미지>:<태그>`입니다. 레지스트리와 이미지 사이가 `/`가 아니라 `#`인 점에 주의하세요.

| 출처 | 예시 |
|---|---|
| NGC | `nvcr.io#nvidia/pytorch:<태그>` |
| Docker Hub | `pytorch/pytorch:<태그>` 또는 `docker.io#pytorch/pytorch:<태그>` |
| 저장해 둔 파일 | `$HOME/images/pytorch.sqsh` (절대 경로. `--container-image=~/...`의 `~`는 셸이 풀지 않습니다) |

### 자주 쓰는 Pyxis 옵션

| 옵션 | 설명 |
|---|---|
| `--container-image=` | 이미지 주소 또는 `.sqsh` 파일 경로 |
| `--container-mounts=SRC:DST[,SRC2:DST2]` | 호스트 경로를 컨테이너에 마운트. `:ro`를 붙이면 읽기 전용 |
| `--container-workdir=` | 컨테이너 안 작업 디렉터리 |
| `--container-name=NAME` | 컨테이너에 이름을 붙여 같은 잡의 다음 step에서 **재사용** |
| `--container-save=PATH.sqsh` | 컨테이너 상태를 squashfs 파일로 저장 |
| `--container-mount-home` / `--no-container-mount-home` | 홈 자동 마운트 켜기, 끄기 |
| `--container-entrypoint` / `--no-container-entrypoint` | 이미지의 ENTRYPOINT 실행 여부 |
| `--container-writable` / `--container-readonly` | 컨테이너 파일시스템 쓰기 가능 여부 |

### 마운트

컨테이너 안에서는 마운트한 경로만 보입니다. 데이터나 코드가 있는 경로를 꼭 마운트하세요.

```bash
--container-mounts=$HOME:$HOME                                  # 홈
--container-mounts=/data/$USER:/data/$USER                      # 큰 데이터
--container-mounts=/data/$USER/ref:/ref:ro                      # 읽기 전용, 다른 경로로
--container-mounts=$HOME:$HOME,/data/$USER:/data/$USER          # 여러 개는 쉼표로
```

## 이미지 저장해 두고 재사용하기

잡마다 이미지를 새로 받으면 시작이 느립니다. 한 번 `.sqsh` 파일로 만들어 두고 재사용하세요.

### 방법 1: Enroot로 import

```bash
mkdir -p ~/images && cd ~/images
enroot import -o pytorch.sqsh docker://nvcr.io#nvidia/pytorch:<태그>
```

이후에는 Pyxis에서 그 파일을 바로 씁니다.

```bash
srun --container-image=$HOME/images/pytorch.sqsh python train.py
```

이미지가 크면 import도 무겁습니다. 로그인 노드 한도에 걸리면 CPU 잡 안에서 하세요.

### 방법 2: 패키지를 설치한 뒤 `--container-save`

베이스 이미지에 패키지를 더 깐 상태를 저장할 때 씁니다. 패키지 설치에는 GPU가 필요 없으니 CPU 잡으로 합니다.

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

Dockerfile로 이미지를 직접 만들 때 씁니다. Podman은 컴퓨팅 노드에 있으므로 CPU 잡 안에서 빌드하고 `.sqsh` 파일로 바꿉니다.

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

### 노드 로컬 캐시

Enroot는 이미지를 풀어 놓는 런타임, 캐시, 데이터 경로를 공유 스토리지가 아니라 **각 노드의 로컬 디스크**에
사람마다 따로 둡니다. 이미지를 풀 때는 작은 파일을 많이 읽고 쓰므로, 공유 스토리지에 두면 모두가 느려지기 때문입니다.

- 노드 로컬 데이터는 잡이 끝나면 지워질 수 있습니다. 보관용으로 쓰지 마세요.
- 보관하고 싶은 이미지는 **`.sqsh` 파일로 만들어 `/home`이나 `/data`에** 두세요.

## Apptainer (Singularity)

SIF 파일 하나로 실행합니다. 이미지를 받는 것은 로그인 노드에서, 실행은 잡 안에서 합니다.

```bash
apptainer pull pytorch.sif docker://nvcr.io/nvidia/pytorch:<태그>
```

```bash
#!/bin/bash
#SBATCH --job-name=sif-train
#SBATCH --partition=gpu-4farm
#SBATCH --account=gpu
#SBATCH --gpus-per-node=4
#SBATCH --time=1-00:00:00
#SBATCH --output=logs/%x-%j.out

apptainer exec --nv pytorch.sif python train.py
```

- `--nv`는 잡이 받은 GPU를 컨테이너 안에서 보이게 합니다.
- 이미지를 새로 만들어야 하면 `apptainer build --fakeroot`를 CPU 잡 안에서 써 주세요.
- 잡 안에서는 Apptainer 캐시(`APPTAINER_CACHEDIR`)가 잡의 `/tmp`를 가리킵니다. -> [환경 변수](storage.md#environment)

## 비공개 레지스트리 (인증)

NGC의 일부 이미지나 비공개 레지스트리는 로그인이 필요합니다. Enroot는 `~/.config/enroot/.credentials` 파일(netrc 형식)에서
인증 정보를 읽습니다.

```bash
mkdir -p ~/.config/enroot
touch ~/.config/enroot/.credentials
chmod 600 ~/.config/enroot/.credentials     # 본인만 읽을 수 있게
```

파일 내용 예시 (자리표시자를 본인 값으로 바꾸세요):

```text
# NGC: login 은 글자 그대로 $oauthtoken 입니다
machine nvcr.io login $oauthtoken password <NGC API 키>

# Docker Hub: 비밀번호 대신 액세스 토큰을 권장합니다
machine auth.docker.io login <Docker Hub 사용자명> password <Docker Hub 액세스 토큰>
```

!!! danger "인증 정보 관리"
    - 파일 권한은 반드시 `600`으로 둡니다.
    - API 키와 토큰을 스크립트, 노트북, Git 저장소에 붙여 넣지 마세요.
    - 키가 노출되었다면 즉시 해당 레지스트리에서 폐기하고 새로 발급하세요.

## 자주 막히는 부분

| 증상 | 원인과 해결 |
|---|---|
| 컨테이너 안에서 GPU가 안 보임 | GPU 잡으로 냈는지(`--account=gpu`, `--gpus-per-node`), Apptainer면 `--nv`를 붙였는지 확인 |
| 홈이 안 보임 | `--container-mounts=$HOME:$HOME` 또는 `--container-mount-home` 추가 |
| `/data`가 안 보임 | `--container-mounts=/data/$USER:/data/$USER` 추가 |
| 이미지 받기가 느림 | 한 번 `.sqsh`나 `.sif`로 저장한 뒤 재사용 |
| 내 명령 대신 다른 것이 실행됨 | 이미지 ENTRYPOINT 때문일 수 있습니다. `--no-container-entrypoint` 추가 |
| 인증 오류(401, unauthorized) | `~/.config/enroot/.credentials`인지, `machine` 주소와 권한(`600`)이 맞는지 확인 |

## 더 읽기

- Enroot: <https://github.com/NVIDIA/enroot>
- Pyxis: <https://github.com/NVIDIA/pyxis>
- Apptainer: <https://apptainer.org/docs/user/latest/>
- 잡 레시피의 컨테이너 예제 -> [잡 레시피](job-recipes.md#container)
