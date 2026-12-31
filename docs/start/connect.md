# 접속하기

클러스터 계정을 받은 뒤 처음 접속하는 순서입니다.

!!! warning "AI 에이전트를 쓴다면"
    AI 에이전트에게 접속이나 파일 전송을 맡기려면 먼저 에이전트에 [AI 에이전트 규칙](../policy/ai-agents.md)을 넣어야 합니다.

## 접속 정보

접속에 필요한 정보는 계정을 발급할 때 관리자가 알려 드립니다. 명령에 나오는 아래 자리표시자를 받은 값으로 바꿔 입력하세요.

| 항목 | 자리표시자 | 설명 |
|------|-----------|------|
| 로그인 노드 주소 | `<로그인 주소>` | SSH 접속 주소 |
| SSH 포트 | `<SSH 포트>` | SSH 접속 포트(학교 안과 밖이 다를 수 있음) |
| 아이디 | `<아이디>` | 클러스터 로그인 아이디 |

받은 값을 잊었다면 내 PC의 `~/.ssh/config`나 [로그인 배너](#banner)에서 확인하세요.

접속하면 **로그인 노드**로 들어갑니다. 여기서 코드를 편집하고 잡을 제출하면, Slurm이 **컴퓨팅 노드**에서 계산을 실행합니다.

로그인 노드는 `login01`과 `login02` 두 대이고, 주소가 서로 다릅니다.

- 접속이 자동으로 분산되지 않으니 둘 중 한 곳을 골라 접속하세요. 한쪽이 느리거나 접속되지 않으면 다른 쪽을 쓰면 됩니다.
- `/home`, `/data`, 모듈, Slurm은 두 노드에서 똑같습니다. 잡은 어느 쪽에서 제출하고 확인해도 됩니다.
- `/tmp`, tmux 세션, 실행 중인 프로세스는 **노드마다 따로** 있습니다. 하던 작업을 이어서 하려면 같은 노드로 접속하세요.
- 허브는 관리자용 서버라서 **접속할 수 없습니다.**
- 로그인한 뒤에는 `ssh login02`처럼 입력해 다른 로그인 노드로 바로 옮겨 갈 수 있습니다.

### 로그인 배너 { #banner }

로그인 노드에 접속하면 터미널에 배너가 나옵니다. 주소와 포트는 모두 배너에서 확인할 수 있습니다.

| 배너의 줄 | 내용 |
|---|---|
| `login01`, `login02` | 로그인 노드별 접속 명령(주소와 SSH 포트 포함) |
| `dashboard` | [웹 대시보드](../guide/monitoring.md#웹-대시보드) 주소 |
| `guide`, `AI agents` | 이 가이드와 AI 에이전트 규칙의 주소 |

배너를 다시 보려면 로그인 노드에서 아래 명령을 실행하세요. VS Code 터미널처럼 배너가 나오지 않는 곳에서도 쓸 수 있습니다.

```bash
cat /etc/motd.d/*
```

## 첫 로그인 { #first-login }

처음에는 터미널에서 받은 비밀번호로 접속해, 나만 아는 새 비밀번호로 바꿉니다.

```bash
ssh -p <SSH 포트> <아이디>@<로그인 주소>
```

1. 받은 비밀번호를 입력하면 비밀번호를 바꾸라는 안내(`You must change your password now and login again!`)가 나옵니다.
2. `Current Password:`에 받은 비밀번호를 한 번 더 입력합니다.
3. `New password:`와 `Retype new password:`에 새 비밀번호를 입력하면 접속이 끊깁니다.
4. 새 비밀번호로 다시 접속합니다.

`ssh-copy-id`, `scp`, VS Code 접속은 비밀번호를 바꾼 다음부터 됩니다. 관리자가 비밀번호를 초기화해 준 뒤에도 같은 순서로 바꾸세요.

## SSH 키 등록 { #ssh-key }

!!! warning "SSH 키부터 등록하세요"
    SSH 키로 접속하면 비밀번호를 틀릴 일이 없습니다. 로그인 노드는 무차별 대입 공격을 막으려고
    **비밀번호를 여러 번 틀린 IP를 차단합니다.** 차단된 IP로는 관리자가 해제할 때까지 접속할 수 없습니다.

### 1. 내 PC에서 SSH 키 만들기

이미 키가 있으면 건너뛰세요.

```bash
# 내 PC(노트북, 데스크톱)의 터미널에서 실행
ssh-keygen -t ed25519 -C "you@example.com"
# 엔터를 몇 번 누르면 ~/.ssh/id_ed25519 (개인키)와 id_ed25519.pub (공개키) 생성
```

### 2. 공개키를 클러스터에 등록

```bash
ssh-copy-id -p <SSH 포트> <아이디>@<로그인 주소>
```

`ssh-copy-id`를 쓸 수 없으면 공개키(`~/.ssh/id_ed25519.pub`) 내용을 클러스터의 `~/.ssh/authorized_keys`에 직접 추가하세요.

### 3. 접속

```bash
ssh -p <SSH 포트> <아이디>@<로그인 주소>
```

처음 접속하면 서버 키의 지문(`SHA256:...`)이 나오고 계속할지 묻습니다. 로그인한 뒤 아래 명령의 지문과 같은지 확인하세요.
`login01`과 `login02`의 지문은 같습니다.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub     # 로그인 노드에서 실행
```

### 4. `~/.ssh/config`로 편하게 접속하기

내 PC의 `~/.ssh/config`에 아래 내용을 추가해 두세요. 다음부터는 `ssh bioai`만 입력하면 접속됩니다.

```sshconfig
Host bioai
    HostName <로그인 주소>
    User <아이디>
    Port <SSH 포트>
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    ServerAliveInterval 60
    ControlMaster auto
    ControlPath ~/.ssh/cm-%C
    ControlPersist 10m
```

`IdentityFile`에는 등록한 키의 개인키 파일을 적으세요. `IdentitiesOnly yes`는 그 키만 보내므로, 내 PC에 키가 여러 개 있어도 접속이 거부되지 않습니다.

`ControlMaster`, `ControlPath`, `ControlPersist`는 이미 열린 접속을 다시 쓰는 설정입니다. 창을 더 열거나 `scp`를 실행해도 새로 로그인하지 않으므로 빠르고,
아래의 접속 빈도 제한에도 걸리지 않습니다. 마지막 창을 닫아도 접속은 10분 동안 유지됩니다.

```bash
ssh bioai
```

<!-- BEGIN GENERATED: rule:ssh-rate -->
한 사람이 새 SSH 접속을 **10분에 100번** 넘게 열면 **10분 동안 새 접속이 차단**됩니다. 24시간 안에 다시 차단되면 차단 시간이 2배씩 늘어나 최대 24시간까지 길어집니다. 차단된 동안 계속 시도해도 늘어납니다. 이미 열어 둔 접속은 끊기지 않습니다.
<!-- END GENERATED: rule:ssh-rate -->

!!! tip "IP가 차단되었다면"
    [오류 메시지로 원인 구분하기](../guide/troubleshooting.md#ban)에서 IP 차단이 맞는지 먼저 확인하세요. 차단이 맞으면 같은 곳의 안내대로
    IP 주소와 시각을 적어 해제를 요청하세요.
    해제된 뒤에는 다시 차단되지 않도록 SSH 키를 등록하세요.

## 비밀번호 바꾸기 { #password }

--8<-- "password.md"

비밀번호, 개인키, 토큰은 메일이나 공유 문서, 채팅에 붙여 넣지 마세요. 관리자는 비밀번호를 묻지 않습니다.

## VS Code로 접속하기

- **Remote-SSH 사용**: VS Code에서 `Remote-SSH: Connect to Host...` -> `bioai`를 선택하세요. 위에서 만든 `~/.ssh/config` 설정이 그대로 적용됩니다.
- **VS Code Tunnel 금지**: 터널 접속은 차단되니 Remote-SSH를 쓰세요. -> [터널 프로그램](../policy/rules.md#tunnel)
- **확장 프로그램은 필요한 것만**: Remote-SSH 서버도 로그인 노드의 내 자원 한도 안에서 실행됩니다. 확장 프로그램이 많으면 느려질 수 있으니 필요한 것만 설치하세요.

## 로그인 노드 사용 규칙

로그인 노드는 모든 사용자가 함께 씁니다. 여기서 학습이나 대용량 전처리를 실행하면 다른 사용자의 접속과 편집까지 느려집니다.
<!-- BEGIN GENERATED: login:limits -->로그인 노드에서는 한 사람이 CPU 16개, 메모리 32 GiB, 프로세스 4,096개까지 쓸 수 있습니다. `/tmp`와 `/var/tmp`에는 합쳐서 50 GiB, 파일 100만 개까지 저장할 수 있습니다.<!-- END GENERATED: login:limits -->

-> [로그인 노드 한도](../policy/rules.md#login)

이 한도면 VS Code로 접속해 코드를 편집하고 가볍게 디버깅하기에 충분합니다.
학습이나 추론 같은 무거운 계산은 로그인 노드에서 실행하지 말고 **`sbatch`로 컴퓨팅 노드에 제출**하세요. -> [Slurm 기초](slurm-basics.md)

| 가능 | 금지 |
|---------|-----------|
| 코드 편집, git, 가벼운 스크립트 | 학습과 추론 직접 실행 |
| `sbatch`로 잡 제출, `sq`로 현황 확인 | 오래 걸리는 대용량 데이터 압축과 복사 |
| 가벼운 빌드, 결과 확인 | `nohup python train.py &` 같은 백그라운드 계산 |

## 컴퓨팅 노드 접속 { #compute-nodes }

컴퓨팅 노드에는 **그 노드에서 내 잡이 실행 중인 동안에만** SSH로 접속할 수 있습니다.

```bash
squeue --me                  # 내 잡이 실행 중인 노드(NODELIST) 확인
ssh <노드 이름>               # 노드에 접속해 nvidia-smi, htop 등으로 상태 확인
```

실행 중인 잡 안에 `srun`으로 셸을 열 수도 있습니다. 새 잡을 제출하지 않으므로 금지된 대화형 잡에 해당하지 않습니다.

```bash
srun --jobid=<JOBID> --overlap --pty bash                  # 잡이 노드 하나에서 실행 중일 때
srun --jobid=<JOBID> --overlap -w <노드 이름> -N1 --pty bash  # 잡이 여러 노드에서 실행 중일 때
```

- 어느 방법이든 잡이 할당받은 CPU, 메모리, GPU만 쓸 수 있고, 잡이 끝나면 셸도 종료됩니다.
- 잡이 여러 노드에서 실행 중이면 그중 어느 노드에나 접속할 수 있습니다.
- 아직 대기 중이거나 이미 끝난 잡에는 접속할 수 없습니다.
- 접속한 셸은 상태 확인과 디버깅에만 쓰고, 잡과 별개인 계산은 실행하지 마세요.
  [잡 밖에서 실행한 프로세스](../policy/rules.md#process-outside-job)는 자동으로 종료됩니다.

클러스터 안에서 다른 노드로 `ssh` 접속할 때는 키와 비밀번호가 필요 없습니다. 다른 로그인 노드에는 잡이 없어도 언제든 접속할 수 있습니다.

## 첫 접속 후 점검 { #첫-접속-후-점검-체크리스트 }

처음 접속했다면 아래 명령으로 계정과 클러스터 상태를 확인해 보세요.

```bash
whoami; hostname              # 내 아이디와 로그인 노드 이름
sinfo                         # 노드 상태가 나오면 Slurm 정상
sq                            # 큐와 파티션별 남은 자원
qos                           # 내가 쓸 수 있는 QoS와 한도
sacctmgr show assoc user=$USER format=Account,QOS%40   # 내 Slurm 계정
module avail 2>&1 | head      # 사용 가능한 소프트웨어 모듈
usage                         # 규칙별 내 현황
```

- **Slurm 계정**: `cpu`와 `gpu`가 모두 나오면 정상, 하나라도 없으면 위 `sacctmgr` 명령의 출력을 붙여 관리자에게 문의 -> [도움 받기](../help.md)
- **모듈과 CUDA 환경**: [소프트웨어 모듈](../guide/modules.md)
- **`/home`과 `/data`의 용도**: [스토리지와 데이터](../guide/storage.md)

## 다음 단계

- 바로 잡 제출하기: [첫 잡 제출하기](first-job.md)
- Slurm 배우기: [Slurm 기초](slurm-basics.md)
- 규정 확인하기: [사용 규정](../policy/rules.md)
