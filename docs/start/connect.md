# 접속하기

클러스터 계정을 처음 받았을 때 해야 할 것들입니다. 순서대로 따라 하세요.

!!! warning "AI 에이전트를 쓴다면"
    AI 에이전트로 접속하거나 전송하려면 그 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)을 반드시 넣어야 합니다.

## 접속 정보

계정을 받을 때 관리자가 아래 정보를 알려 드립니다. 이 문서에서는 자리표시자로 씁니다.

| 항목 | 자리표시자 | 설명 |
|------|-----------|------|
| 로그인 노드 주소 | `<로그인 주소>` | SSH로 접속할 대상 |
| SSH 포트 | `<SSH 포트>` | 접속 위치(학교 안, 밖)에 따라 다를 수 있습니다 |
| 아이디 | `<아이디>` | 클러스터에서 쓰는 내 아이디 |

접속하면 **로그인 노드**에 있게 됩니다. 여기서 코드를 편집하고 Slurm에 잡을 제출합니다.
계산은 로그인 노드가 아니라 **컴퓨팅 노드**에서 Slurm을 통해 실행됩니다.

## SSH 키 등록 { #ssh-key }

가장 먼저 해야 하는 단계입니다.

!!! warning "왜 키를 쓰나요"
    로그인 노드에는 무차별 대입 차단이 항상 켜져 있습니다. **비밀번호를 여러 번 틀리면 접속한 IP가
    차단되고, 관리자가 풀 때까지 그 IP로는 접속할 수 없습니다.** SSH 키로 접속하면 비밀번호를 틀릴 일이 없습니다.

### 1. 내 PC에서 SSH 키 만들기

이미 키가 있으면 건너뛰세요.

```bash
# 본인 PC(노트북, 데스크톱)의 터미널에서 실행
ssh-keygen -t ed25519 -C "you@example.com"
# 엔터 몇 번이면 ~/.ssh/id_ed25519 (개인키)와 id_ed25519.pub (공개키)가 생깁니다
```

### 2. 공개키를 클러스터에 등록

```bash
ssh-copy-id -p <SSH 포트> <아이디>@<로그인 주소>
```

`ssh-copy-id`가 없거나 안 되면, 공개키(`~/.ssh/id_ed25519.pub`) 내용을 클러스터의 `~/.ssh/authorized_keys`에 직접 추가하면 됩니다.

### 3. 접속

```bash
ssh -p <SSH 포트> <아이디>@<로그인 주소>
```

### 4. `~/.ssh/config`로 편하게 접속하기

강력히 추천합니다. 내 PC의 `~/.ssh/config`에 아래를 넣어 두면 `ssh bioai` 한 줄로 접속됩니다.

```sshconfig
Host bioai
    HostName <로그인 주소>
    User <아이디>
    Port <SSH 포트>
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60
    ControlMaster auto
    ControlPath ~/.ssh/cm-%C
    ControlPersist 10m
```

`ControlMaster` 세 줄은 한 번 연 접속을 다시 쓰고, 마지막 창을 닫은 뒤에도 10분 동안 열어 둡니다. 창을 여러 개 열거나
`scp`를 할 때도 새로 로그인하지 않으니 빨라지고, 접속 횟수 한도에도 걸리지 않습니다.

```bash
ssh bioai
```

<!-- BEGIN GENERATED: rule:ssh-rate -->
한 사람이 **10분 동안 새 SSH 접속을 100번** 넘게 열면 새 접속이 **10분 동안 차단**됩니다. 차단 중에 계속 시도하면 최대 60분까지 늘어납니다. 열려 있는 접속은 유지됩니다.
<!-- END GENERATED: rule:ssh-rate -->

!!! tip "IP가 차단되었다면"
    [도움 받기](../help.md)의 방법으로 관리자에게 차단 해제를 요청해 주세요. 접속하려던 IP 주소와 시각을 함께 적어 주시면 빨리 풀어
    드릴 수 있습니다. 풀린 뒤에는 꼭 SSH 키를 등록해 주세요.

## VS Code로 접속하기

- **VS Code Remote-SSH**는 위의 `~/.ssh/config`를 그대로 인식합니다. VS Code에서 `Remote-SSH: Connect to Host...` -> `bioai`를 선택하세요.
- **VS Code Tunnel은 금지이며 차단됩니다.** 반드시 **Remote-SSH**를 쓰세요. -> [터널 프로그램](../policy/rules.md#tunnel)
- Remote-SSH의 서버 프로세스도 로그인 노드의 내 자원 한도 안에서 실행됩니다. 확장 프로그램을 너무 많이 켜 두면 느려질 수 있습니다.

## 로그인 노드 사용 규칙

로그인 노드는 **모두가 함께 쓰는 현관**입니다. 여기서 무거운 계산(학습, 대용량 전처리 등)을 돌리면 다른 사람의 접속과
편집까지 느려집니다. 그래서 <!-- BEGIN GENERATED: login:limits -->로그인 노드에서는 한 사람이 CPU 16개, 메모리 32 GiB, 프로세스 4,096개까지 쓸 수 있습니다.<!-- END GENERATED: login:limits -->

VS Code 접속, 코드 편집, 가벼운 디버깅은 이 한도 안에서 충분히 할 수 있습니다.
학습, 추론 같은 **실제 계산은 반드시 `sbatch`로 컴퓨팅 노드에 제출**하세요. -> [Slurm 기초](slurm-basics.md)

| 해도 됨 | 하면 안 됨 |
|---------|-----------|
| 코드 편집, git, 가벼운 스크립트 | 학습, 추론을 로그인 노드에서 직접 실행 |
| `sbatch`로 잡 제출, `sq`로 현황 보기 | 대용량 데이터 압축, 복사를 로그인 노드에서 오래 실행 |
| 가벼운 빌드, 결과 확인 | `nohup python train.py &` 같은 백그라운드 계산 |

## 컴퓨팅 노드 접속: 내 잡이 실행 중인 노드만 { #compute-nodes }

컴퓨팅 노드에는 **그 노드에서 내 잡이 실행 중인 동안에만** SSH로 접속할 수 있습니다.
접속한 셸은 그 잡에 속해서 그 잡이 받은 CPU, 메모리, GPU만 쓰고, 잡이 끝나면 함께 끝납니다.

```bash
squeue --me                  # 내 잡이 실행 중인 노드(NODELIST) 확인
ssh <노드 이름>               # 그 노드에 접속. 여기서 nvidia-smi, htop 등으로 상태 확인
```

`srun`으로 실행 중인 내 잡 안에 셸을 하나 더 열 수도 있습니다. 새 잡을 내는 것이 아니라 이미 실행 중인 내 잡에
붙는 것이라, 대화형 잡을 막는 규칙에 걸리지 않습니다.

```bash
srun --jobid=<JOBID> --overlap --pty bash                  # 잡이 노드 하나에서 실행 중일 때
srun --jobid=<JOBID> --overlap -w <노드 이름> -N1 --pty bash  # 여러 노드 가운데 한 곳
```

- 두 방법 모두 그 잡이 받은 CPU, 메모리, GPU 안에서만 돌고, 잡이 끝나면 셸도 끝납니다.
- 잡이 없는 노드에는 들어갈 수 없습니다. 끝난 잡이나 대기 중인 잡에도 붙을 수 없습니다.
- 잡이 실행 중인 노드가 여럿이면 그중 어느 노드에든 들어갈 수 있습니다.
- 상태를 보고 디버깅하는 데만 쓰세요. 컴퓨팅 노드에서 잡 밖으로 계산을 띄우지 마세요.
  [컴퓨팅 노드의 Slurm 잡 밖 프로세스](../policy/rules.md#process-outside-job)는 자동으로 종료됩니다.

## 첫 접속 후 점검 체크리스트

접속했다면 아래를 한 번 실행해 보세요. 계정과 클러스터가 정상인지 확인하는 용도입니다.

```bash
whoami; hostname              # 로그인 노드에 내 계정으로 들어왔는지
sinfo                         # 노드 상태가 보이면 Slurm 정상
sq                            # 큐와 파티션별 남은 자원
qos                           # 내가 쓸 수 있는 QoS와 한도
sacctmgr show assoc user=$USER format=Account,QOS%40   # 내 Slurm 계정: CPU 잡과 GPU 잡의 계정
module avail 2>&1 | head      # 사용 가능한 소프트웨어 모듈
usage                         # 규칙별 내 현황
```

- 모든 사람이 `cpu`와 `gpu` 두 계정을 갖습니다. 둘 중 하나가 없으면 관리자에게 알려 주세요. -> [도움 받기](../help.md)
- 모듈과 CUDA 환경 -> [소프트웨어 모듈](../guide/modules.md)
- 공유 공간(`/home`, `/data`)과 그 쓰임 -> [스토리지와 데이터](../guide/storage.md)

## 다음 단계

- 바로 잡을 돌려 보고 싶다면 -> [첫 잡 제출하기](first-job.md)
- Slurm을 처음 쓴다면 -> [Slurm 기초](slurm-basics.md)
- 규칙부터 확인하고 싶다면 -> [사용 규정](../policy/rules.md)
