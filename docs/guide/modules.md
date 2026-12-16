# 소프트웨어 모듈

컴파일러, MPI, CUDA 같은 공용 소프트웨어를 원하는 버전으로 **불러와 쓰는** 방법입니다. 환경 모듈 도구로 **Lmod**를 씁니다.
어느 노드에서나 같은 소프트웨어를 쓸 수 있습니다.

## 환경 모듈이란

모듈을 로드하면 **현재 셸의** `PATH`와 라이브러리 경로가 바뀌어 원하는 버전의 소프트웨어를 쓸 수 있습니다. 시스템이나 다른 사용자에게는
영향이 없습니다.

```bash
module avail                 # 로드할 수 있는 모듈
module avail cuda            # CUDA 모듈만 보기
module load cuda/<버전>      # 특정 버전 로드
module list                  # 현재 로드된 모듈
module unload cuda           # 로드 해제
module purge                 # 모두 해제
module spider <이름>         # 검색 (avail에 나오지 않는 모듈 포함)
module show cuda/<버전>      # 모듈이 바꾸는 환경 변수
```

!!! note
    모듈은 **현재 셸에만** 적용됩니다. 배치 잡에서 쓰려면 **스크립트 안에서** `module load`를 실행하세요.
    -> [배치 잡에서 환경 준비](#batch)

## 컴파일러와 MPI

로그인하면 기본 컴파일러와 MPI 모듈이 로드됩니다(`module list`로 확인). FFTW, HDF5, PETSc 같은 라이브러리 모듈은
**컴파일러와 MPI 조합마다 따로** 있어서, 맞는 컴파일러와 MPI를 로드해야 `module avail`에 나옵니다.

```bash
module list                       # 로드된 컴파일러와 MPI
module spider fftw                # 설치된 FFTW 버전
module spider fftw/<버전>         # 먼저 로드해야 할 모듈
```

- `module spider`에 나온 컴파일러와 MPI 모듈을 먼저 로드한 뒤 라이브러리를 로드하세요.
- 컴파일러를 바꿀 때는 `module swap`을 쓰세요(예: `module swap gnu16 intel`). 컴파일러에 맞춘 다른 모듈도 함께 바뀝니다.
- MPI 프로그램은 잡 안에서 `srun`으로 실행하세요. -> [MPI 잡](job-recipes.md#mpi)

## CUDA 버전 고르기

CUDA는 드라이버와 툴킷으로 나뉩니다. 버전은 툴킷만 고를 수 있습니다.

| 구성 | 제공 방식 | 확인 방법 |
|---|---|---|
| NVIDIA 드라이버 | 시스템에 설치 | GPU 잡 안에서 `nvidia-smi` |
| CUDA 툴킷 (`nvcc` 등) | Lmod 모듈 또는 컨테이너 | `module avail cuda` |

```bash
module avail cuda            # 설치된 CUDA 모듈 목록
module load cuda/<버전>      # 목록에 있는 버전 로드
nvcc --version               # 로드된 버전 확인
```

- 설치된 버전은 바뀔 수 있으니 `module avail cuda`로 확인하세요.
- 나중에 결과를 재현해야 하는 잡이라면 버전까지 적어 로드하세요.
- 원하는 버전이 없으면 CUDA가 포함된 [컨테이너](containers.md)를 쓰거나 [홈에 직접 설치](#직접-설치하는-소프트웨어)하세요.

!!! tip "로그인 노드에서 `nvidia-smi`가 안 될 때"
    로그인 노드에는 GPU가 없습니다. GPU 잡 안에서 확인하세요. -> [GPU 잡](../start/first-job.md#gpu)

## uv로 만드는 Python 환경 { #python-환경-uv }

Python 환경을 만들 때는 **[uv](https://docs.astral.sh/uv/)**를 권장합니다. 설치가 빠르고, `uv.lock`이 있으면 어디서나 같은 버전의 패키지를
설치할 수 있습니다. 딥러닝 작업은 대부분 CUDA가 포함된 pip 휠을 설치한 uv 환경이나 [컨테이너](containers.md)로 충분합니다.

```bash
# uv 설치 (처음 한 번만. 설치 위치는 ~/.local/bin)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 새 프로젝트
uv init myproject && cd myproject
uv python install 3.12        # 필요한 Python 버전 설치
uv add torch                  # CUDA 버전 지정 방법은 uv 공식 문서의 PyTorch 안내 참고
uv run python train.py        # 활성화 없이 프로젝트 환경으로 실행
```

### 팁

| 상황 | 방법 |
|---|---|
| PyTorch, TensorFlow만 사용 | CUDA 런타임이 pip 휠에 들어 있어 `module load cuda`는 대개 불필요(드라이버와 호환되는지만 확인) |
| CUDA 코드 직접 컴파일(커스텀 커널 등) | `module load cuda/<버전>`으로 `nvcc` 버전 맞추기 |
| 홈 용량 절약 | `uv cache prune`으로 쓰지 않는 캐시 정리 |
| 다른 곳에서 환경 재현 | `pyproject.toml`과 `uv.lock`을 함께 복사한 뒤 `uv sync` 실행 |
| conda 환경 사용 | 공용 conda(Miniforge) 사용. 새 프로젝트부터는 uv 권장 -> [Conda](#conda) |

## 배치 잡에서 환경 준비 { #batch }

환경은 **항상 잡 스크립트 안에서** 준비하세요. 로그인 노드에서 미리 해 둔 `module load`나 환경 활성화에 의존하면 제출할 때마다 결과가 달라질 수 있습니다.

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

더 많은 예시는 [잡 레시피](job-recipes.md#environment)를 참고하세요.

## 모듈을 쓸 때 지킬 것 { #practice }

- **빌드할 때와 실행할 때 같은 컴파일러와 MPI를 로드하세요.** 예를 들어 `gnu16`과 `openmpi5`로 빌드한 프로그램은 잡에서도
  같은 모듈을 로드하고 실행하세요. 모듈이 다르면 라이브러리를 찾지 못하거나 잘못 동작합니다.
- **잡 스크립트에서는 버전까지 지정해 로드하세요**(`module load gnu16/16.2.0 openmpi5/5.0.11`). 그래야 기본 버전이 바뀌어도 같은 결과가
  나옵니다.
- **`~/.bashrc` 같은 시작 파일에는 모듈을 많이 넣지 마세요.** 모든 셸과 잡에 적용되어, 문제가 생겼을 때 원인을 찾기 어렵습니다.
- **환경이 꼬이면 `module purge` 후 필요한 모듈만 다시 로드하세요.** 로그인할 때 로드된 기본 모듈까지 해제되니,
  기본 상태로 되돌리려면 `module restore`를 실행하세요.

### Conda와 함께 쓸 때 { #conda }

공용 conda는 Miniforge(`miniforge` 모듈)입니다. 로그인할 때 함께 로드되므로 `conda`와 `mamba`를 바로 쓸 수 있습니다. 기본 채널은 `conda-forge`와
`bioconda`입니다. 공용 `base` 환경에는 패키지를 설치할 수 없으니 내 환경을 만들어 쓰세요.

```bash
conda create -n myenv python=3.12
conda activate myenv
```

잡 스크립트에서는 `conda activate` 앞에 `module load miniforge`를 넣으세요. `conda.sh`의 경로를 직접 적을 필요가 없습니다.

```bash
module load miniforge
conda activate myenv
python train.py
```

conda 환경을 컴파일러나 MPI 모듈과 함께 쓰면 `PATH`와 라이브러리 경로가 충돌해 엉뚱한 `python`이나 MPI가 실행될 수 있습니다.

- **문제가 생겼을 때**: `conda deactivate`와 `module purge`를 차례로 실행해 모두 해제한 뒤, 필요한 것만 하나씩 다시 켜면서 `which python`,
  `which mpirun`으로 확인하세요.
- **홈에 Conda를 직접 설치했을 때**: base 환경이 자동으로 켜지지 않게 `conda config --set auto_activate_base false`를 실행하고, 필요할 때만 `conda activate`를 쓰세요.
- **새 Python 환경**: [uv](#python-환경-uv)를 권장합니다.

## 직접 설치하는 소프트웨어

먼저 `module spider <이름>`으로 이미 설치되어 있는지 확인하세요. 없으면 홈에 바로 설치해 쓸 수 있습니다.

| 소프트웨어 | 설치 방법 |
|---|---|
| Python 패키지 | [uv](#python-환경-uv) |
| 생물정보학 도구, 명령줄 도구 | [Conda](#conda). 패키지 검색은 `conda search <이름>` |
| Docker 이미지로 배포되는 소프트웨어 | [컨테이너](containers.md) |
| CUDA, 컴파일러, 소스에서 빌드하는 소프트웨어 | EasyBuild(아래 예시)나 Spack(`module load spack`) |

EasyBuild는 홈의 `~/.local/easybuild`에 설치하고 모듈 파일도 만듭니다. 빌드는 로그인 노드가 아니라 CPU 잡 안에서 하세요.

```bash
module load EasyBuild
eb --search '^CUDA-'                                # 설치할 수 있는 버전 검색
eb CUDA-<버전>.eb --robot --accept-eula-for=CUDA    # 설치 (CPU 잡 안에서 실행, CUDA 사용 약관 동의)

module use ~/.local/easybuild/modules/all           # 설치한 모듈을 module avail에 추가
module load CUDA/<버전>
```

- **직접 만든 모듈 파일**: `module use ~/modulefiles`로 추가하세요.
- **여러 사람이 함께 쓸 소프트웨어**: 이름, 버전, 공식 페이지를 적어 [관리자에게 요청](../help.md)하세요. 설치가 끝나면 모두가 `module load`로 쓸 수 있습니다.

## 더 읽기

- Lmod 사용자 가이드: <https://lmod.readthedocs.io/>
- 실행 환경 전체를 이미지로 쓰기: [컨테이너](containers.md)
- 잡에서 환경 준비 예시: [잡 레시피](job-recipes.md#environment)
