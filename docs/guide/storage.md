# 스토리지와 데이터

공간별 용도와 한도, 공유 스토리지의 I/O를 줄이는 방법, 데이터를 옮기는 방법입니다.

## 두 가지 개인 공간

공유 스토리지에는 사용자마다 개인 공간이 두 곳 있습니다. 어느 노드에서나 같은 경로로 보입니다.

| 공간 | 특징 | 용도 |
|------|------|-----------|
| `/home/<아이디>` | 개인 홈 | 코드, 스크립트, 설정, 실행 환경, 보관할 결과 |
| `/data/<아이디>` | 대용량 데이터 공간 | 데이터셋, 참조 데이터, 체크포인트, 컨테이너 이미지 |

- **접근 권한**: 기본 설정에서는 다른 사용자가 읽을 수 없습니다.
- **한도**: 두 공간 모두 계정마다 용량과 파일 수 한도가 있습니다. -> [용량과 파일 수 한도](#quota)

```bash
df -h /home /data             # 공간 전체의 용량
```

잡을 실행하면 그 노드에 잡 전용 `/tmp`도 생깁니다. 잡이 끝나면 삭제되니, 압축을 푼 실행 환경이나 데이터셋처럼
잡을 실행하는 동안만 필요한 파일을 두세요.

- **GPU 노드의 `/tmp`**: 빠른 NVMe 디스크입니다. 잡을 시작할 때 큰 데이터의 압축을 여기에 풀어서 쓰세요.
- **CPU 노드의 `/tmp`**: 메모리에 저장되므로 파일 크기만큼 **잡의 메모리를 씁니다**. 큰 파일은 `/data`에 두세요.
- **로그인 노드의 `/tmp`, `/var/tmp`**: 두 곳을 합쳐 사용자마다 용량과 파일 수 한도가 있고, 오래 쓰지 않은 파일은 삭제됩니다.
  여기에 둔 파일은 잡에서 보이지 않습니다. -> [로그인 노드 한도](../policy/rules.md#login)

## 환경 변수 { #environment }

로그인하거나 잡을 실행하면 아래 환경 변수가 자동으로 설정됩니다. 직접 설정한 값이 있으면 그 값이 우선합니다.
패키지 캐시는 작은 파일이 많아서, 잡 안에서는 잡의 `/tmp`에 저장합니다.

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

| 파일 | 위치 |
|------|--------|
| 코드, 스크립트, 설정 파일(`~/.bashrc` 등) | `/home` |
| 데이터셋(묶음 파일), 참조 데이터, 학습 중 체크포인트 | `/data/<아이디>` |
| 보관할 결과와 최종 모델 | `/home` 또는 `/data/<아이디>` |
| 압축을 푼 실행 환경과 데이터셋, 임시 파일 | 잡의 `/tmp` |
| 보관할 컨테이너 이미지(`.sqsh`, `.sif`) | `/home` 또는 `/data/<아이디>` |

### 백업과 공용 소프트웨어 { #backup }

- **백업 없음**: `/home`과 `/data`는 백업하지 않습니다. 삭제하거나 덮어쓴 파일, 디스크 장애로 잃은 파일은 복구할 수 없습니다.
  **중요한 파일은 클러스터에만 두지 말고**, 원본 데이터와 최종 결과를 연구실의 저장소에도 보관하세요.
- **공용 소프트웨어**: 모듈과 함께 `/sw`와 `/opt/ohpc/pub`에 있으며, 어느 노드에서나 같은 경로로 쓸 수 있습니다. 필요한 소프트웨어가 없으면
  [직접 설치하는 소프트웨어](modules.md#직접-설치하는-소프트웨어)를 참고하세요.

## 공유 스토리지 I/O 줄이기 { #io }

`/home`과 `/data`는 큰 파일을 순서대로 읽고 쓸 때는 빠르지만, 작은 파일을 많이 열고 닫을 때는 느립니다.
잡 하나가 작은 파일 수십만 개를 한꺼번에 읽으면 다른 사람의 잡은 물론 `ls`까지 느려질 수 있습니다.
내 잡과 로그인 세션의 I/O 점유율은 `usage io`로 확인하세요.

--8<-- "io-rules.md"

## 여러 노드에서 같은 파일 잠그기 { #lock }

여러 노드의 잡이 작업 목록 같은 파일을 함께 고칠 때는 POSIX 잠금을 쓰세요. Python에서는 `fcntl.lockf`입니다. `flock` 명령과 `fcntl.flock`은
같은 노드 안에서만 서로를 막습니다. 다른 노드의 잡은 잠긴 줄 모르고 같은 파일을 고칠 수 있습니다.

```python
import fcntl

with open("queue.lock", "a+") as lock:
    fcntl.lockf(lock, fcntl.LOCK_EX)    # 다른 노드의 잡도 여기서 기다림
    ...                                 # 파일 고치기
```

## 선점에 대비한 체크포인트 { #checkpoint }

`low`, `medium`, `long` QoS의 잡은 **선점**되어 큐로 돌아갈 수 있습니다. 다시 시작한 잡은 스크립트를 **처음부터** 실행합니다.

- 체크포인트를 주기적으로 저장하세요(예: epoch마다 `/data/<아이디>/` 아래에 저장).
- 시작할 때 체크포인트가 있으면 이어서 학습하도록 코드를 작성하세요.

<!-- BEGIN GENERATED: slurm:preempt_signal:now -->잡이 선점되면 Slurm이 `--signal`로 지정한 신호를 즉시 보냅니다. 지정하지 않았다면 모든 프로세스에 **SIGTERM**을 보냅니다.<!-- END GENERATED: slurm:preempt_signal:now -->
`trap`으로 신호를 받아 체크포인트를 저장하세요. -> [체크포인트와 재시작](job-recipes.md#checkpoint), [선점](../reference/slurm.md#preemption)

## 데이터 옮기기 { #transfer }

!!! warning "AI 에이전트로 전송할 때"
    먼저 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)을 넣어야 합니다. 접속 재시도 제한, 동시 전송 금지 등 전송할 때 지켜야 할 규칙이 있습니다.

내 PC의 터미널에서 실행하세요. `<로그인 주소>`와 `<SSH 포트>`는 [로그인 배너](../start/connect.md#banner)에서 확인하세요.

```bash
# 업로드 (rsync 권장: 이어서 전송, 바뀐 파일만 전송)
rsync -avP -e "ssh -p <SSH 포트>" ./dataset/ <아이디>@<로그인 주소>:/data/<아이디>/dataset/

# 다운로드
rsync -avP -e "ssh -p <SSH 포트>" <아이디>@<로그인 주소>:/data/<아이디>/results/ ./results/

# 파일 하나 업로드
scp -P <SSH 포트> file.tar.gz <아이디>@<로그인 주소>:/data/<아이디>/
```

- **대용량 전송**: 중간에 끊겨도 이어서 보낼 수 있는 `rsync -avP`를 쓰세요.
- **여러 파일 전송**: `rsync`나 `scp` 한 번으로 보내거나 `tar`로 묶어서 보내세요. 파일마다 `scp`를 따로 실행하면 그때마다 새 SSH 접속이
  생겨 학교 보안 장비가 내 주소를 차단할 수 있습니다. -> [학교 보안 장비의 차단](../policy/rules.md#campus-ssh-limit)

  ```bash
  # 금지: 파일마다 새 접속
  for f in *.fastq.gz; do scp -P <SSH 포트> "$f" <아이디>@<로그인 주소>:/data/<아이디>/raw/; done

  # 권장: 한 번에 전송
  rsync -avP -e "ssh -p <SSH 포트>" ./*.fastq.gz <아이디>@<로그인 주소>:/data/<아이디>/raw/
  ```
- **외부 데이터셋 내려받기**: 큰 데이터셋은 로그인 노드가 아니라 **CPU 잡 안에서** `/data`로 내려받으세요.

## 용량과 파일 수 한도 { #quota }

계정마다 `/home`은 <!-- BEGIN GENERATED: quota:/home:block_hard -->5 TiB<!-- END GENERATED: quota:/home:block_hard -->와 파일 <!-- BEGIN GENERATED: quota:/home:inode_hard -->2,500만 개<!-- END GENERATED: quota:/home:inode_hard -->, `/data`는 <!-- BEGIN GENERATED: quota:/data:block_hard -->50 TiB<!-- END GENERATED: quota:/data:block_hard -->와 파일 <!-- BEGIN GENERATED: quota:/data:inode_hard -->1억 개<!-- END GENERATED: quota:/data:inode_hard -->까지 쓸 수 있습니다. `/home`이나 `/data` 중 한 곳이라도 한도를 초과하면 그 공간에 더 저장할 수 없고
새 Slurm 잡도 제출할 수 없습니다. 실행 중인 잡은 계속 실행됩니다. 급할 때 예외를 신청하는 방법은 [한도 예외](../policy/rules.md#disk-exception)를 참고하세요.

- `/home`과 `/data`의 내 용량과 파일 수는 `du`가 아니라 <!-- BEGIN GENERATED: command:usage:storage -->`usage storage`<!-- END GENERATED: command:usage:storage -->로 확인하세요.
- 필요 없는 중간 결과와 오래된 체크포인트는 정리해 주세요.
- 패키지 캐시는 아래 명령으로 정리하세요. 필요한 패키지는 다음에 설치할 때 다시 내려받습니다.

  ```bash
  uv cache prune                                 # uv
  pip cache purge                                # pip
  module load miniforge && conda clean --all     # conda
  ```

## 더 읽기

- 컨테이너 이미지 보관: [컨테이너](containers.md)
- 선점: [Slurm 레퍼런스](../reference/slurm.md#preemption)
