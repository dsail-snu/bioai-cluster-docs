# 소프트웨어 모듈

여러 버전의 소프트웨어(컴파일러, MPI, CUDA 등)를 **명령 한 줄로 바꿔 쓰는** 방법입니다. 클러스터는
**Lmod**(환경 모듈)를 쓰며, 공용 소프트웨어는 모든 노드에서 똑같이 보입니다.

## 환경 모듈이란

`module load`로 특정 소프트웨어와 버전을 **현재 셸 환경에 추가**하고, `module unload`로 뺍니다. 시스템 전체를
건드리지 않고 내 세션의 `PATH`, 라이브러리 경로만 바꿉니다.

```bash
module avail                 # 지금 불러올 수 있는 모듈
module avail cuda            # cuda 관련만
module load cuda/<버전>      # 특정 버전 로드
module list                  # 현재 로드된 모듈
module unload cuda           # 빼기
module purge                 # 전부 초기화
module spider <이름>         # 검색 (컴파일러나 MPI에 딸려 있어 avail에 안 보이는 것까지)
module show cuda/<버전>      # 이 모듈이 어떤 환경 변수를 바꾸는지
```

| 명령 | 언제 쓰나 |
|---|---|
| `module avail` | 무엇이 설치되어 있는지 볼 때 |
| `module load` / `unload` | 쓰거나 뺄 때 |
| `module list` | 지금 무엇이 로드되어 있는지 볼 때 |
| `module purge` | 환경이 꼬였을 때 처음부터 다시 |
| `module spider` | `avail`에 안 보이는 모듈을 찾을 때 |

!!! note
    모듈은 **셸 세션 단위**입니다. 배치 잡에서 쓰려면 **스크립트 안에서** `module load`를 호출하세요.
    ([배치 잡에서 환경 준비](#batch))

## 컴파일러와 MPI

로그인하면 기본 컴파일러와 MPI 모듈이 이미 로드되어 있습니다(`module list`로 확인). 라이브러리 모듈(FFTW, HDF5, PETSc 등)은
**컴파일러와 MPI에 딸려** 있어서, 그 컴파일러와 MPI를 로드해야 `module avail`에 보입니다.

```bash
module list                       # 기본으로 로드된 컴파일러와 MPI
module spider fftw                # FFTW가 어떤 컴파일러, MPI와 함께 있는지
module spider fftw/<버전>         # 함께 로드해야 할 모듈
```

- `module spider`가 알려 준 컴파일러와 MPI 모듈을 먼저 로드하면 그 라이브러리가 `module avail`에 보입니다.
- 다른 컴파일러를 쓰려면 `module swap`으로 지금 컴파일러를 바꿉니다(예: `module swap gnu12 gnu13`). 딸린 모듈도 함께 바뀝니다.
- MPI 프로그램은 잡 안에서 `srun`으로 실행합니다. -> [MPI 잡](job-recipes.md#mpi)

## CUDA 버전 고르기

CUDA는 두 부분으로 나뉩니다.

| 구성 | 어디서 오나 | 확인 |
|---|---|---|
| NVIDIA 드라이버 | 시스템에 설치됨 | `nvidia-smi` (GPU 노드의 잡 안에서) |
| CUDA 툴킷 (`nvcc` 등) | Lmod 모듈 또는 컨테이너 | `module avail cuda` |

```bash
module avail cuda            # 설치된 CUDA 모듈 목록
module load cuda/<버전>      # 목록에서 골라 로드
nvcc --version               # 로드된 버전 확인
```

- 설치된 버전 목록은 바뀔 수 있습니다. 항상 `module avail cuda`로 확인하세요.
- 재현이 중요한 잡은 버전까지 적어서 로드하세요.
- 원하는 버전이 없으면 관리자에게 요청하거나, CUDA가 들어 있는 [컨테이너](containers.md)를 쓰세요.

!!! tip "로그인 노드에서 `nvidia-smi`가 안 될 때"
    로그인 노드에는 GPU가 없습니다. GPU는 GPU 잡 안에서 확인하세요. ([첫 잡 제출하기](../start/first-job.md#gpu))

## uv로 만드는 Python 환경 { #python-환경-uv }

Python 환경은 **[uv](https://docs.astral.sh/uv/)를 권장합니다.** 환경은 프로젝트 디렉터리 안에 생기고,
`uv.lock` 덕분에 누가 어디서 실행해도 같은 패키지 버전을 씁니다. 설치가 빠르고, 내려받은 패키지는
한 곳에 캐시해 다시 받지 않습니다. 대부분의 딥러닝 작업은 **uv 환경 + CUDA가 포함된 pip 휠**이나
**[컨테이너](containers.md)**로 충분합니다.

```bash
# uv 설치 (처음 한 번, 홈의 ~/.local/bin 에 설치됩니다. 설치 방법은 uv 공식 문서 참고)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 새 프로젝트
uv init myproject && cd myproject
uv python install 3.12        # 필요한 Python 버전도 uv가 받아 둡니다
uv add torch                  # CUDA 버전에 맞는 정확한 지정은 pytorch.org 와 uv 문서의 PyTorch 안내 참고
uv run python train.py        # 프로젝트 환경으로 실행 (활성화가 필요 없습니다)
```

### 팁

| 상황 | 방법 |
|---|---|
| PyTorch, TensorFlow만 쓴다 | pip 휠에 CUDA 런타임이 들어 있어 보통 `module load cuda`가 필요 없습니다 (드라이버만 맞으면 됨) |
| 직접 CUDA 코드를 컴파일한다 (custom 커널 등) | `module load cuda/<버전>`으로 `nvcc`를 맞춥니다 |
| 홈 용량을 아끼고 싶다 | `uv cache prune`으로 쓰지 않는 캐시를 정리 |
| 환경을 다른 곳에서 재현하고 싶다 | `pyproject.toml`과 `uv.lock`을 함께 두면 `uv sync`로 똑같이 만듭니다 |
| 이미 conda 환경이 있다 | 그대로 써도 됩니다. 새 프로젝트부터 uv로 옮기는 것을 권장합니다 |

## 배치 잡에서 환경 준비 { #batch }

```bash
#!/bin/bash
#SBATCH --job-name=build-and-run
#SBATCH --cpus-per-task=8
#SBATCH --time=02:00:00
#SBATCH --output=logs/%x-%j.out

set -euo pipefail

# (선택) 모듈
# module load cuda/<버전>

# 프로젝트 디렉터리에서 uv 환경으로 실행
cd ~/myproject
uv run python run.py
```

!!! warning
    환경은 **항상 잡 스크립트 안에서** 준비하세요. 그래야 어디서 실행해도 같은 결과가 나옵니다.
    로그인 노드에서 해 둔 `module load`나 환경 활성화에 기대지 마세요.

더 많은 예제는 [잡 레시피](job-recipes.md#environment)를 보세요.

## 모듈을 쓸 때 지킬 것 { #practice }

- **컴파일할 때와 실행할 때 같은 컴파일러와 MPI를 로드하세요.** `gnu12`와 `openmpi4`로 빌드한 프로그램은 잡에서도
  같은 모듈로 실행합니다. 다르면 실행할 때 라이브러리를 찾지 못하거나 엉뚱하게 동작합니다.
- 잡 스크립트에는 필요한 모듈을 **버전까지** 적어 로드하세요(`module load gnu12/12.2.0 openmpi4/4.1.5`). 나중에 기본 버전이
  바뀌어도 같은 결과가 나옵니다.
- `~/.bashrc` 같은 시작 파일에 모듈을 많이 넣어 두지 마세요. 모든 셸과 잡에 섞여 들어가 원인을 찾기 어려운 문제가 생깁니다.
- 환경이 꼬였다면 `module purge` 뒤에 필요한 모듈만 다시 로드하세요. `module purge`는 로그인할 때 로드된 기본 모듈까지 빼므로,
  기본 상태로 돌아가려면 `module restore`를 씁니다.

### Conda와 함께 쓸 때 { #conda }

클러스터에는 공용 Conda가 없습니다. 홈에 직접 설치한 Conda 환경을 모듈과 함께 쓰면 두 쪽이 `PATH`와 라이브러리 경로를 서로
덮어써서 다른 `python`이나 MPI가 잡히기 쉽습니다.

- 문제가 생기면 `conda deactivate`, `module purge` 순서로 둘 다 끈 뒤, 필요한 것만 하나씩 켜고 `which python`, `which mpirun`으로
  확인하세요.
- `~/.bashrc`의 `conda init` 블록이 로그인할 때마다 base 환경을 켜면 모듈과 섞입니다. `conda config --set auto_activate_base false`로
  끄고, 필요할 때만 `conda activate`하세요.
- 새로 Python 환경을 만든다면 [uv](#python-환경-uv)를 권장합니다.

## 직접 설치하는 소프트웨어

- 여러 사람이 쓸 소프트웨어가 필요하면 [관리자에게 요청](../help.md)하세요. 설치되면 모두가 `module load`로 씁니다.
- 나만 쓸 소프트웨어는 홈에 설치하고, 원하면 개인 모듈 파일을 만들어 `module use ~/modulefiles`로 추가할 수 있습니다.
- Spack, EasyBuild 모듈로 홈에 직접 빌드할 수도 있습니다(`module avail spack`, `module avail EasyBuild`).
  빌드는 로그인 노드가 아니라 CPU 잡 안에서 하세요.

## 더 읽기

- Lmod 사용자 가이드: <https://lmod.readthedocs.io/>
- 환경을 통째로 가져오기 -> [컨테이너](containers.md)
- 잡에서 환경 준비 예제 -> [잡 레시피](job-recipes.md#environment)
