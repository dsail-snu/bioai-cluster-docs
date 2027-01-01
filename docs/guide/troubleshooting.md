# 자주 묻는 질문과 문제 해결

자주 겪는 문제의 원인과 해결 방법을 증상별로 정리했습니다.

## 접속

### 접속이 갑자기 안 되고 비밀번호도 안 먹어요 { #ban }

내 PC에 나온 오류 메시지로 원인을 구분하세요.

| 메시지 | 원인 | 대처 |
|---|---|---|
| `Permission denied` | 아이디나 비밀번호 오류, 또는 비밀번호를 여러 번 틀려 내 계정의 비밀번호 로그인이 잠시 차단됨 | 계속 시도하면 IP까지 차단되므로 중단. 아이디를 확인하고 15분 뒤 재시도. 등록한 SSH 키가 있으면 키로 접속 |
| `Connection refused`, `Connection timed out` | 주소나 포트 오류, 또는 접속 IP 차단 | 아래 순서로 확인 |

1. 주소와 포트가 맞는지 확인합니다. -> [접속 정보](../start/connect.md#접속-정보)
2. 다른 로그인 노드로 접속해 봅니다. 접속되면 그 노드를 쓰세요.
3. 휴대폰 테더링처럼 다른 네트워크에서 접속해 봅니다. 여기서만 접속되면 원래 네트워크의 IP가 차단된 것입니다.
4. 원래 네트워크로 돌아와 내 PC에서 `curl -4 https://ifconfig.me`로 IP 주소를 확인합니다. 이 주소와 접속을 시도한 시각, 오류 메시지를 적어
   관리자에게 해제를 요청하세요. -> [도움 받기](../help.md)

SSH 키를 등록해 두면 비밀번호를 틀려 차단될 일이 없습니다. -> [SSH 키 등록](../start/connect.md#ssh-key)

### `Too many authentication failures`가 나와요 { #too-many-keys }

- **원인**: 내 PC의 SSH 에이전트에 키가 여러 개 있어, 맞는 키를 보내기 전에 접속이 끊겼습니다. 이 접속도 로그인 실패로 세므로 반복되면 IP가 차단됩니다.
- **해결**: 내 PC의 `~/.ssh/config`에서 `Host bioai` 아래에 `IdentityFile`과 `IdentitiesOnly yes`를 넣으세요. -> [접속하기](../start/connect.md)

### `Password change required but no TTY available`이 나와요

관리자에게 받은 비밀번호를 아직 바꾸지 않아서, 파일 전송이나 편집기 접속이 거부된 것입니다. 터미널에서 `ssh`로 한 번 접속해 새 비밀번호로 바꾸세요.
-> [첫 로그인](../start/connect.md#first-login)

### 비밀번호를 잊어버렸어요

SSH 키를 등록했다면 비밀번호 없이 계속 접속할 수 있습니다. `passwd`는 현재 비밀번호를 먼저 물으니, 새 비밀번호가 필요하면 아이디를 적어
관리자에게 초기화를 요청하세요. -> [도움 받기](../help.md)

### `REMOTE HOST IDENTIFICATION HAS CHANGED`가 나와요 { #host-key }

- **원인**: 내 PC에 저장된 서버 키와 접속한 서버의 키가 다릅니다.
- **확인**: 이미 접속해 둔 터미널이나 다른 PC로 접속한 로그인 노드에서 `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`를 실행해, 메시지에 나온
  지문(`SHA256:...`)과 같은지 비교하세요. `login01`과 `login02`의 지문은 같습니다.
- **해결**: 지문이 같으면 내 PC에서 `ssh-keygen -R "[<로그인 주소>]:<SSH 포트>"`로 저장된 키를 지우고 다시 접속하세요.
  지문이 다르면 비밀번호를 입력하지 말고, 메시지에 나온 지문을 적어 관리자에게 알려 주세요.

### 접속이 잠깐 거부됐다가 풀려요

- **원인**: 짧은 시간에 SSH 접속을 너무 많이 새로 열어 잠시 차단됐을 수 있습니다. -> [SSH 접속 빈도](../policy/rules.md#ssh-rate)
- **확인**: 노드별 내 접속 수와 한도는 `usage`의 `SSH session rate` 줄에서 확인하세요.
- **해결**: `~/.ssh/config`에 `ControlMaster`를 설정해 이미 열린 연결을 다시 쓰세요. -> [접속하기](../start/connect.md)

### `This server is for administrators only`가 나오고 접속이 끊겨요 { #hub }

- **원인**: 관리자용 서버인 허브에 접속했습니다.
- **해결**: 로그인 노드(`login01`이나 `login02`)로 접속하세요. 아이디와 비밀번호는 같습니다.
  `~/.ssh/config`나 VS Code에 허브 주소가 남아 있으면 로그인 노드 주소로 바꾸세요. -> [접속하기](../start/connect.md)

### 컴퓨팅 노드에 `ssh`했더니 거부돼요

- **원인**: 컴퓨팅 노드에는 **그 노드에서 내 잡이 실행 중일 때만** 접속할 수 있습니다.
- **해결**: `squeue --me`로 내 잡이 실행 중인 노드를 확인한 뒤 그 노드로 접속하세요. 키는 필요 없으니 `IdentityFile` 설정이나 `-i` 옵션은 빼도 됩니다. -> [컴퓨팅 노드 접속](../start/connect.md#compute-nodes)

### 로그인 노드가 느리거나 내 프로세스가 죽어요

- **원인**: 로그인 노드의 사용자별 자원 한도를 초과했을 수 있습니다. <!-- BEGIN GENERATED: login:limits -->로그인 노드에서는 한 사람이 CPU 16개, 메모리 32 GiB, 프로세스 4,096개까지 쓸 수 있습니다. `/tmp`와 `/var/tmp`에는 합쳐서 50 GiB, 파일 100만 개까지 저장할 수 있습니다.<!-- END GENERATED: login:limits -->
- **확인**: 현재 사용량은 `usage login-node`로 확인하세요.
- **해결**: **무거운 계산은 로그인 노드 대신 `sbatch` 잡으로** 실행하세요. -> [첫 잡 제출하기](../start/first-job.md)

### `Disk quota exceeded`가 나오며 파일을 쓸 수 없어요 { #disk-quota }

파일을 저장하려던 공간이 한도에 도달했습니다. 경로에 따라 아래처럼 해결하세요.

- **`/home`, `/data`**: `usage storage`로 용량과 파일 수를 확인하고, 필요 없는 파일을 지우거나 작은 파일을 묶으세요. -> [스토리지 한도](../policy/rules.md#disk)
- **로그인 노드의 `/tmp`, `/var/tmp`**: 두 곳을 합쳐 사용자마다 용량과 파일 수 한도가 있습니다.
  `usage login-node`로 내 사용량을 확인하고 필요 없는 파일을 지우세요. 큰 임시 파일은 잡의 `/tmp`나 `/data`에 두세요.
  -> [로그인 노드 한도](../policy/rules.md#login)

## 잡이 실행되지 않고 대기할 때 { #pending }

대기 사유는 `squeue --me`의 `NODELIST(REASON)` 열이나 `sq`로 확인하세요. `sq -W`는 사유별로 묶어 보여 줍니다.

| 사유 | 뜻 | 대처 |
|------|-----|------|
| `Resources` | 요청한 자원이 아직 부족함 | 기다리면 시작. `--time`을 줄이면 빈 자리에서 먼저 시작 가능 |
| `Priority` | 우선순위가 더 높은 잡이 있음 | 기다리면 시작. `--time`을 실제 걸리는 시간에 가깝게 줄이면 더 빨리 시작 가능 |
| `QOSMaxLicensePerUser` | GPU 잡: `high`나 `steinegger` 잡이 이미 실행 중(사용자당 동시 1개). CPU 잡: 내 CPU 잡이 쓰는 CPU가 QoS의 사용자당 한도에 도달 | 앞의 잡이 끝나면 시작. 급하지 않은 GPU 잡은 `--qos`를 빼고 `low`로 제출 |
| `AssocMaxJobsLimit` | 동시 실행 잡 수가 계정 한도에 도달 | 내 다른 잡이 끝나면 시작. 한도는 `sacctmgr show assoc user=$USER format=Account,MaxJobs`로 확인 |
| `QOSMaxCpuPerUserLimit` 등 `QOSMax*PerUser` | 내 잡이 쓰는 자원이 QoS의 사용자당 한도에 도달 | 내 다른 잡이 끝나면 시작. 한도는 `qos`, 내 잡이 쓰는 자원은 `sq -m`으로 확인 |
| `QOSMax*PerJob`, `QOSMin*` | 요청이 QoS의 잡당 허용 범위를 벗어남 | 기다려도 시작하지 않음. 잡을 취소하고 요청을 고쳐 다시 제출 |
| `ReqNodeNotAvail`, `Reserved for maintenance` | 노드가 점검 중이거나 중단됨. 또는 `--time`이 길어 점검 전에 잡이 끝나지 않음 | 점검이 끝나면 시작. 점검 시각은 `scontrol show res`로, 중단 노드와 이유는 `sinfo -R`로 확인 |
| `Dependency` | 선행 잡(`--dependency`)을 기다리는 중 | 선행 잡의 상태 확인 |
| `DependencyNeverSatisfied` | 선행 잡이 실패하는 등 조건을 충족할 수 없음 | 잡은 자동 취소됨. 선행 잡의 문제를 해결한 뒤 다시 제출 |
| `BeginTime` | `--begin`으로 지정한 시각을 기다리는 중 | 정상. 지정한 시각이 지나면 시작 |
| `JobHeldUser` | 내가 잡을 보류함(`scontrol hold`) | `scontrol release <JOBID>`로 보류 해제 |
| `JobHeldAdmin` | 관리자가 잡을 보류함 | `scontrol show job <JOBID>`의 출력을 붙여 관리자에게 문의 |
| `launch failed requeued held` | 노드 문제로 잡을 시작하지 못해 보류됨 | `scancel <JOBID>`로 취소한 뒤 다시 제출 |
| `JobArrayTaskLimit` | 배열 잡의 동시 실행 수(`%N`)에 도달 | 정상. 앞의 태스크가 끝나면 시작 |
| `QOSNotAllowed` | 파티션이 허용하지 않는 QoS를 지정함 | 잡을 취소하고 `--qos` 없이 다시 제출 |
| `PartitionConfig` | 요청이 파티션 설정과 맞지 않음 | `scontrol show job <JOBID>`로 요청을 확인한 뒤 고쳐서 다시 제출 |

대기 중인 잡은 그대로 두세요. 취소했다가 다시 제출하면 순서가 뒤로 밀리고, 여러 번 제출하면 제출 잡 수만 늘어납니다.

자세한 상태는 아래 명령으로 확인합니다.

```bash
squeue --me --start                                      # 예상 시작 시각
scontrol show job <JOBID> | grep -iE 'Reason|JobState|TRES'
sprio -j <JOBID> -l                                      # 우선순위 구성
qos                                                      # 내 QoS와 한도
```

QoS와 우선순위를 정하는 기준은 [Slurm 레퍼런스](../reference/slurm.md#qos)를 참고하세요.

## 제출이 거부될 때

거부된 이유는 제출할 때 화면에 나옵니다. 새 잡을 제출할 수 있는지는 `usage submit`으로도 확인할 수 있습니다.

### 대화형 잡이 거부돼요 { #interactive }

- **원인**: 대화형 잡(`salloc`, 로그인 노드에서 직접 실행하는 `srun`)은 쓸 수 없습니다.
- **해결**: 같은 명령을 배치 스크립트에 넣어 `sbatch`로 제출하세요. 디버깅도 짧은 배치 잡으로 하고, 출력은 `tail -f`로
  `--output` 파일을 열어 확인하세요. -> [잡 제출 규칙](../policy/rules.md#jobs)

### GPU 수가 맞지 않는다고 거부돼요

- **원인**: GPU 파티션마다 요청할 수 있는 노드당 GPU 수가 정해져 있습니다.
- **해결**: 오류 메시지에 나온 수로 다시 요청하세요. -> [GPU 잡](../start/first-job.md#gpu)

<!-- BEGIN GENERATED: submit:refusals -->
### `Job violates accounting/QOS policy`

제출 잡 한도를 넘어 제출이 거부되었습니다. 대기 중인 잡과 실행 중인 잡을 합쳐 한 사람이 **200개**까지 제출할 수 있습니다. 배열 잡은 태스크 수만큼 셉니다. 먼저 제출한 잡이 끝나기를 기다리거나 필요 없는 잡을 취소한 뒤 다시 제출하세요. 지금 내 잡 수는 `squeue --me -h -r | wc -l`로 확인할 수 있습니다.

### `Your membership ended on`

계정 종료일이 지나 새 잡을 제출할 수 없습니다. 이미 실행 중인 잡은 계속 실행됩니다. 로그인은 메시지에 적힌 날까지 할 수 있으니 그 전에 파일을 옮겨 주세요. 종료일이 잘못되어 있으면 관리자에게 알려 주세요.

### `Your disk use on`

메시지에 적힌 공간이 용량이나 파일 수 한도에 도달했습니다. 공간을 비울 때까지 그곳에 파일을 더 쓸 수 없고 새 잡도 제출할 수 없습니다. 이미 실행 중인 잡은 계속 실행됩니다. `usage storage`로 사용량을 확인해 공간을 비우세요. 비우고 나면 곧 다시 제출할 수 있습니다.
<!-- END GENERATED: submit:refusals -->

### `Job violates accounting/QOS policy`: 잡 하나가 QoS 한도를 초과할 때

- **원인**: 제출 잡 수가 한도 안이라면 잡 하나의 요청이 QoS 한도를 초과했습니다. 예를 들어 CPU 잡의 `--qos=high`에 하루보다 긴
  `--time`을 적거나, 사용자당 CPU 한도보다 많은 CPU를 요청한 경우입니다.
- **해결**: 요청을 한도 안으로 줄이세요. `high`의 최대 실행 시간보다 긴 CPU 잡은 `--qos`를 빼고 `low`로 제출하세요. -> [QoS](../reference/slurm.md#qos)

### `Requested node configuration is not available`

- **원인**: 노드 한 대에서 쓸 수 있는 자원보다 많이 요청했습니다. GPU 노드에서 CPU만 쓰는 잡은 쓸 수 있는 CPU가 특히 적습니다.
- **해결**: `sq`나 `sinfo -N -l`로 노드별 자원을 확인하고 요청을 줄이세요. -> [GPU 노드에서 CPU만 쓰는 잡](../start/first-job.md#cpu-on-gpu)

### `Invalid account or account/partition combination specified`

- **원인**: 쓸 수 없는 계정을 지정했습니다.
- **해결**: `--account`를 빼고 제출하세요. 계정은 `cpu`나 `gpu`로 자동으로 정해집니다. 내 계정은
  `sacctmgr show assoc user=$USER format=Account,QOS%40`으로 확인하세요.

### `Invalid qos specification`

- **원인**: 내가 쓸 수 없거나 파티션이 허용하지 않는 QoS를 지정했습니다(예: `h100x4`나 `cpu`에 `steinegger`).
- **해결**: 보통은 `--qos`를 빼고 제출하면 됩니다. 내 QoS는 `qos -m`으로, 파티션마다 쓸 수 있는 QoS는 [QoS](../reference/slurm.md#qos) 표에서 확인하세요.

### 메모리나 CPU 옵션이 거부되거나 무시돼요 { #메모리나-cpu-옵션이-거절되거나-무시돼요 }

- **메모리 옵션**: `--mem`, `--mem-per-cpu`, `--mem-per-gpu`를 적으면 제출이 거부됩니다. 메모리는 CPU 잡이면 CPU 수에, GPU 잡이면 GPU 수에 비례해 자동으로
  할당됩니다. CPU 잡에서 메모리가 더 필요하면 CPU를 더 요청하세요.
- **GPU 잡의 CPU 옵션**: `--cpus-per-task`, `--cpus-per-gpu`, `--exclusive`는 무시되고 안내 메시지가 나옵니다.

## 실행 중 문제

### 코드나 컨테이너에서 GPU가 안 보여요 { #no-gpu }

`torch.cuda.is_available()`이 `False`라면 아래 순서로 확인하세요.

1. 로그인 노드가 아니라 잡 안에서 실행했는지 확인합니다. 로그인 노드에는 GPU가 없습니다.
2. GPU를 요청했는지 확인합니다(`--gres=gpu:h100:4`).
3. 잡 안에서 `echo $CUDA_VISIBLE_DEVICES`와 `nvidia-smi`로 할당된 GPU를 확인합니다.
4. pip 휠의 CUDA 버전이 드라이버와 호환되는지 확인합니다. 확실하지 않으면 CUDA가 포함된 [컨테이너](containers.md)를 쓰세요.

### 잡이 메모리 부족으로 죽어요 { #oom }

- **원인**: 잡이 할당받은 메모리를 초과하면 `oom-kill`로 종료됩니다.
- **사용량 확인**: 끝난 잡은 `sacct -j <JOBID> --format=JobID,MaxRSS,ReqMem,State`,
  실행 중인 잡은 `sstat -j <JOBID> --format=MaxRSS`로 확인하세요.
- **메모리 늘리기**: 메모리는 CPU 잡이면 CPU 수에, GPU 잡이면 GPU 수에 비례해 할당됩니다. CPU 잡이라면 CPU를 더 요청하세요.
- **임시 파일 옮기기**: CPU 노드에서는 잡의 `/tmp`에 쓴 파일도 잡이 쓰는 메모리로 셉니다. 큰 임시 파일은 `/data`에 두세요. -> [스토리지](storage.md)

### 잡이 갑자기 다시 큐로 돌아갔어요 { #requeue }

실행 중이던 잡이 다시 대기 상태(`PD`)로 돌아갔다면, 단계가 더 높은 QoS의 잡에 **선점**됐을 수 있습니다(예: `low` 잡은 `high` 잡에 선점되고, `h200`에서는 `steinegger` 잡에도 선점됨).

```bash
sacct -D -j <JOBID> --format=JobID,Partition,State,Reason,Elapsed   # PREEMPTED면 선점 (-D: 이전 실행 기록까지 표시)
```

- <!-- BEGIN GENERATED: slurm:preempt_signal:now -->잡이 선점되면 Slurm이 `--signal`로 지정한 신호를 즉시 보냅니다. 지정하지 않았다면 모든 프로세스에 **SIGTERM**을 보냅니다.<!-- END GENERATED: slurm:preempt_signal:now -->
  `trap`으로 신호를 받아 체크포인트를 저장하세요. -> [선점](../reference/slurm.md#preemption), [체크포인트와 재시작](job-recipes.md#checkpoint)
- 선점되면 안 되는 잡은 `--qos=high`로 제출하세요. 최대 하루까지 실행되고, GPU 잡은 사용자당 동시에 1개만 실행됩니다. -> [QoS](../reference/slurm.md#qos)

### 잡이 갑자기 취소됐어요 { #cancelled }

```bash
sacct -j <JOBID> -X --format=JobID,State%30,ExitCode,Reason%30,AdminComment%40
```

`State`와 `AdminComment` 열에서 이유를 확인하세요.

- **`TIMEOUT`**: `--time`으로 정한 실행 시간을 초과했습니다.
- **`OUT_OF_MEMORY`**: 할당받은 메모리를 초과했습니다. -> [메모리 부족](#oom)
- **`NODE_FAIL`**: 노드에 문제가 생겼습니다. 잡이 큐로 돌아가지 않았다면 다시 제출하세요.
- **`CANCELLED by 1234`**: 숫자는 잡을 취소한 계정의 번호입니다. `id -u`의 값과 같으면 내 계정에서 취소한 잡입니다.
- **`AdminComment`가 `cluster-rule-cancel maintenance-window`**: 클러스터 점검으로 취소됐습니다. -> [점검과 GPU 진단](../policy/rules.md#maintenance)
- **`AdminComment`가 `cluster-rule-cancel gpu-idle`**: [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](../policy/rules.md#gpu-idle) 규칙에 따라 취소됐습니다. GPU 사용률은 `usage gpu <JOBID>`로 확인하세요.

### 프로그램이 비정상 종료됐을 때 코어 덤프

코어 파일은 기본적으로 저장되지 않습니다. 저장하려면 잡 스크립트 안에서 `ulimit -c unlimited`를 실행하세요.

저장된 파일은 프로그램을 실행한 노드에서 `coredumpctl list`로 확인하고, 가장 최근 파일은 `coredumpctl dump -o core`로 꺼내세요.
컴퓨팅 노드에는 내 잡이 실행 중일 때만 접속할 수 있습니다.

### `module: command not found`, 또는 원하는 CUDA 버전이 없어요

설치된 버전은 `module avail cuda`로 확인하세요. 원하는 버전이 없으면 CUDA가 포함된 [컨테이너](containers.md)를 쓰거나
홈에 직접 설치하세요. -> [직접 설치하는 소프트웨어](modules.md#직접-설치하는-소프트웨어)

### conda 경로를 찾을 수 없다고 나와요 { #anaconda }

공용 conda는 `/sw/software/miniforge` 하나이고 항상 최신 버전입니다. 내가 만든 conda 환경은 그대로 쓸 수 있고, 예전 경로나 버전을
직접 적은 곳만 바꾸면 됩니다.

| 예전 경로를 쓰는 곳 | 바꾸는 방법 |
|---|---|
| 스크립트에 적은 `source <경로>/etc/profile.d/conda.sh` | `module load miniforge`로 변경 |
| 스크립트에 적은 `<경로>/bin/conda` | `module load miniforge`를 넣고 `conda`로 변경 |
| `module load miniforge/<버전>` | 버전을 빼고 `module load miniforge`로 변경 |
| 공용 conda의 Python으로 만든 venv | [uv](modules.md#python-환경-uv)로 다시 만들기 |
| `~/.bashrc`의 `conda initialize` 블록 | 지워도 됨. 로그인하면 `conda`가 자동으로 로드됨 |

예전 경로는 `/opt/ohpc/pub/anaconda3`와 `/sw/software/miniforge/<버전>`입니다.

-> [Conda와 함께 쓸 때](modules.md#conda)

### Ray가 `/tmp/ray` 권한 오류로 시작하지 않아요

- **원인**: Ray는 기본적으로 노드의 `/tmp/ray`에 소켓과 로그를 저장합니다.
- **해결**: 스크립트에서 잡마다 다른 경로를 지정하세요.

```bash
export RAY_TMPDIR=/tmp/ray-$SLURM_JOB_ID      # ray.init()과 ray start가 사용하는 경로
```

`/tmp` 아래의 짧은 경로를 쓰세요. Ray의 소켓 경로는 107바이트까지라서 `/home` 아래의 긴 경로를 쓰면 실패할 수 있습니다.

### `/home`이나 `/data` 접근이 느려요

- **원인**: 공유 스토리지에 I/O가 몰렸을 수 있습니다.
- **해결**: 내 잡이 읽고 쓴 양은 `usage io`로 확인하고, 작은 파일이 많은 작업은 잡의 `/tmp`에서 하세요. -> [스토리지](storage.md#io)

## 자원

### 파티션은 어떻게 고르나요?

직접 고르지 않아도 됩니다. CPU 잡은 `cpu`에, GPU 잡은 GPU 종류와 수에 맞는 파티션에 자동으로 들어갑니다. QoS는 지정하지 않으면
`low`입니다. -> [파티션](../reference/slurm.md#partitions), [QoS](../reference/slurm.md#qos)

### 내가 자원을 얼마나 썼는지 보고 싶어요

```bash
sshare -U                # 내 fairshare

# 기간별 내 CPU, GPU 사용 시간
sreport cluster AccountUtilizationByUser user=$USER start=<시작 날짜> -T cpu,gres/gpu -t hours
```

## AI 에이전트로 잡 제출이나 SSH를 해도 되나요?

됩니다. 먼저 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)을 넣어야 합니다. 에이전트가 실행한 모든 일의 책임은 그 에이전트를 실행한
사용자에게 있습니다.

## 그래도 안 되면

**잡 ID, 오류 메시지 원문, 실행한 명령**과 그동안 시도해 본 방법을 적어 관리자에게 문의하세요. `scontrol show job <JOBID>`와 `sacct -j <JOBID>`의 출력도
함께 보내 주시면 더 빨리 도와드릴 수 있습니다. -> [도움 받기](../help.md)
