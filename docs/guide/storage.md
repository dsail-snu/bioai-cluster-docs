# 스토리지와 데이터

어디에 무엇을 두어야 하는지, 공유 스토리지를 느리게 만들지 않으려면 무엇을 조심해야 하는지 정리합니다.

## 두 가지 공유 공간

모든 노드에서 같은 경로로 보이는 공유 파일시스템이 둘 있습니다.

| 공간 | 용도 | 권장 사용 |
|------|------|-----------|
| `/home/<아이디>` | 개인 홈 | 코드, 스크립트, 설정, 실행 환경, 남길 결과 |
| `/data/<아이디>` | 큰 데이터 공간 | 데이터셋, 참조 데이터, 체크포인트, 컨테이너 이미지 |

두 공간 모두 다른 사람은 읽을 수 없게 만들어져 있습니다. 함께 써야 하는 파일은 관리자에게 문의하세요.

```bash
df -h /home /data             # 공간 전체의 용량
```

잡마다 노드 로컬 `/tmp`도 따로 있습니다. 잡이 끝나면 지워지므로, 풀어 놓은 실행 환경이나 압축을 푼 데이터셋처럼
한 잡 동안만 쓰는 파일을 둡니다.

- GPU 노드의 `/tmp`는 빠른 NVMe 디스크입니다. 큰 데이터를 잡이 시작할 때 풀어 두고 쓰기 좋습니다.
- CPU 노드의 `/tmp`는 메모리 위에 있습니다. 여기에 쓴 파일은 **잡의 메모리로** 셉니다. 큰 파일은 `/data`에 두세요.

## 환경 변수 { #environment }

클러스터는 모든 로그인과 잡에 아래 환경 변수를 정해 둡니다. 직접 설정한 값이 있으면 그 값을 씁니다.
잡 안에서 몇몇 값이 다른 이유는, 작은 파일이 많은 캐시를 잡의 `/tmp`(노드 로컬, 잡이 끝나면 지워짐)에 두기 위해서입니다.

<!-- BEGIN GENERATED: env:table -->
| 변수 | 로그인 | 잡 안 |
|---|---|---|
| `AIDER_READ` | `/etc/ai-agent-rules/AGENTS.md` | 같음 |
| `APPTAINER_CACHEDIR` | 없음 | `/tmp/apptainer-cache` |
| `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` | `/etc/ai-agent-rules` | 같음 |
| `PIP_CACHE_DIR` | 없음 | `/tmp/pip-cache` |
| `UV_CACHE_DIR` | 없음 | `/tmp/uv-cache` |
<!-- END GENERATED: env:table -->

## 공간별 용도

| 무엇 | 어디에 |
|------|--------|
| 코드, 스크립트, `~/.bashrc` (작은 파일, 자주 편집) | `/home` |
| 데이터셋(묶음 파일), 참조 데이터, 학습 중 체크포인트 | `/data/<아이디>` |
| 남길 결과와 최종 모델 | `/home` 또는 `/data/<아이디>` |
| 풀어 놓은 실행 환경, 압축을 푼 데이터셋, 임시 파일 | 잡의 `/tmp` |
| 보관할 컨테이너 이미지(`.sqsh`, `.sif`) | `/home` 또는 `/data/<아이디>` |

## 공유 스토리지 사용법 { #io }

공유 스토리지는 모든 사람이 함께 씁니다. 한 사람이 작은 파일을 엄청나게 많이 읽고 쓰면 모두가 느려집니다.

- **작은 파일 수백만 개 대신 묶음 포맷**(tar, WebDataset, HDF5, Arrow, Parquet 등)을 쓰세요. FASTQ, BAM 같은 큰 파일은
  그대로 두어도 괜찮습니다.
- 작은 파일이 많은 데이터는 잡이 시작할 때 **잡의 `/tmp`에 한 번 풀어서** 읽으세요.
- 같은 파일을 수많은 잡이 동시에 읽으면 그 파일이 있는 서버가 바빠집니다. 배열 잡은 동시 실행 수를 제한하세요(`--array=0-99%20`).
- 로그를 아주 자주(한 줄씩, 초당 수백 번) 쓰지 마세요. 버퍼에 모았다가 쓰면 됩니다.
- 내 사용량은 <!-- BEGIN GENERATED: command:usage:storage -->`usage storage`<!-- END GENERATED: command:usage:storage -->로 봅니다: <!-- BEGIN GENERATED: command:usage:storage:what -->내 용량과 파일 수, 경고 수준과 한도, 정리 후보 폴더, 정리 예정 /scratch 파일<!-- END GENERATED: command:usage:storage:what -->.

<!-- BEGIN GENERATED: quota:section -->
사람마다 정해진 스토리지 한도는 없습니다. 사용량은 `usage storage`로 보실 수 있습니다.
<!-- END GENERATED: quota:section -->

## 체크포인트 (선점 대비)

밀려날 수 있는 파티션에 낸 잡은 **선점**되어 다시 큐로 돌아갈 수 있습니다. 다시 시작된 잡은 **처음부터** 실행되기 때문에:

- **주기적으로 체크포인트를 저장**하고 (예: epoch마다 `/data/<아이디>/` 아래에),
- 시작할 때 **체크포인트가 있으면 이어서 학습**하도록 코드를 작성하세요.

<!-- BEGIN GENERATED: slurm:preempt_signal:now -->잡에 곧바로 `--signal`로 정한 신호가 옵니다. 정하지 않았으면 모든 프로세스에 **SIGTERM**이 옵니다.<!-- END GENERATED: slurm:preempt_signal:now -->
그 신호를 `trap`으로 받아 체크포인트를 남기세요. 예시는 [체크포인트와 재시작](job-recipes.md#checkpoint)에 있습니다. -> [선점](../reference/slurm.md#preemption)

## 데이터 옮기기

!!! warning "AI 에이전트로 전송할 때"
    AI 에이전트로 전송하려면 그 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)(접속 재시도 횟수와 간격, 전송을 한꺼번에
    띄우지 않기 등)을 반드시 넣어야 합니다.

내 PC와 클러스터 사이 (`<로그인 주소>`, `<SSH 포트>`는 계정을 받을 때 함께 알려 드립니다):

```bash
# 업로드 (rsync 권장: 끊겨도 이어받고, 바뀐 것만 보냄)
rsync -avP -e "ssh -p <SSH 포트>" ./dataset/ <아이디>@<로그인 주소>:/data/<아이디>/dataset/

# 다운로드
rsync -avP -e "ssh -p <SSH 포트>" <아이디>@<로그인 주소>:/data/<아이디>/results/ ./results/

# scp 한 번 전송
scp -P <SSH 포트> file.tar.gz <아이디>@<로그인 주소>:/data/<아이디>/
```

- 대용량은 `rsync -avP`가 안전합니다 (이어받기, 검증, 진행률).
- 외부에서 큰 데이터셋을 받을 때는 **CPU 잡 안에서** 받아 `/data`에 두세요. 로그인 노드의 자원 한도에 걸리지 않고,
  로그인 노드를 쓰는 다른 사람도 느려지지 않습니다.

## 더 읽기

- 컨테이너 이미지 보관 -> [컨테이너](containers.md)
- 선점과 파티션 -> [Slurm 레퍼런스](../reference/slurm.md#preemption)
