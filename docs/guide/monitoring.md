# 모니터링과 상태 확인

지금 클러스터가 얼마나 바쁜지, 내 잡이 자원을 잘 쓰고 있는지 확인하는 방법입니다.

노드, 파티션, QoS 같은 클러스터 구성은 늘 현재 값을 보여 주는 `sq`, `qos`, `sinfo`로 확인하세요.

## 자원 현황 한눈에 보기: `sq` { #sq }

`sq`는 모든 노드에 설치된 클러스터 현황 명령입니다. 큐를 상태별 색으로 보여 주고, 파티션별로 CPU, 메모리, GPU가
얼마나 남았는지 표로 보여 줍니다. 표에는 잡이 실제로 요청할 수 있는 자원만 셉니다. 그래서 표의 숫자가 바로 지금
요청할 수 있는 양입니다.

```bash
sq              # 내 잡 + 파티션별 남은 자원
sq -a           # 모든 사람의 잡
sq -U           # 사람마다 쓰고 있는 자원
sq -W           # 잡이 왜 기다리는지
sq --help       # 전체 옵션 (항상 최신)
```

- 자원 표의 각 칸은 `사용/전체`입니다.
- 노드 상태(`STATE`)는 `idle`(비어 있음), `mix`(일부 사용), `alloc`(꽉 참), `drain`(관리자가 새 잡을 막음),
  `down`(쓸 수 없음), `maint`(점검 중) 가운데 하나입니다. 새 잡을 받지 못하는 노드는 빨간색으로 보입니다.
- Slurm이 주는 전체 상태(`mixed+drain` 등)는 `sq --detail`로 봅니다.
- 대기 중인 잡에는 Slurm의 대기 사유 코드(`(Priority)`, `(Resources)` 등)가 그대로 나옵니다.
  사유별 대처는 [문제 해결](troubleshooting.md#pending)에 있습니다.

## 내가 쓸 수 있는 몫: `qos` { #qos }

`sq`가 "클러스터에 자원이 얼마나 남았나"를 보여 준다면, `qos`는 **"내가 그중 얼마를 쓸 수 있나"**를 보여 줍니다.
클러스터가 한가해 보이는데 내 잡이 `(QOSMaxCpuPerUserLimit)` 같은 사유로 대기 중이라면 이쪽을 보세요.

```bash
qos         # 내가 쓸 수 있는 QoS와 우선순위, 한도, 지금 쓰고 있는 양
qos --help  # 전체 옵션 (항상 최신)
```

QoS가 무엇인지는 [Slurm 레퍼런스](../reference/slurm.md#qos)에 있습니다.

## 규칙별 내 현황: `usage` { #usage }

`usage`는 규칙마다 내가 지금 어디쯤인지 보여 줍니다. 한도에 가까우면 노란색, 넘으면 빨간색입니다.

<!-- BEGIN GENERATED: commands:table -->
| 명령 | 내용 |
|---|---|
| `qos` | 잡 제출에 쓸 수 있는 내 QoS |
| `sq` | 큐, 사용자별 사용 자원, 파티션별 남은 자원 |
| `usage` | 규칙별 내 현황 (경고, 한도, 취소) |
| `usage gpu` | 잡의 실제 GPU 사용: 사용률, SM 활동, 메모리, 전력 (실행 중이거나 끝난 잡) |
| `usage storage` | 내 용량과 파일 수, 경고 수준과 한도, 정리 후보 폴더, 정리 예정 /scratch 파일 |
| `usage io` | 공유 스토리지 I/O 점유율, 내 잡과 로그인 노드 세션의 I/O, 과다 점유 여부 |
| `usage submit` | 새 잡 거부 여부와 이유: 제출 잡 한도, 제출 보류 |
| `usage login-node` | 이 로그인 노드의 내 CPU, 메모리, 프로세스 수와 사용자별 자원 한도 |
<!-- END GENERATED: commands:table -->

```bash
usage                 # 모든 규칙의 내 현황을 한 화면에
usage gpu <JOBID>     # 그 잡이 받은 GPU를 실제로 얼마나 썼는지
usage storage         # /home, /data 경로별 내 사용량과 한도
usage io              # 공유 스토리지 I/O 가운데 내 몫
usage submit          # 지금 새 잡을 낼 수 있는지, 없다면 그 이유
usage login-node      # 이 로그인 노드에서 내가 쓰는 CPU, 메모리, 프로세스 수
usage -h              # 전체 하위 명령과 옵션
```

- 잡이 제출할 때 거부되거나 오래 기다리면 먼저 `usage submit`과 `qos`를 보세요.
- 내 디렉터리 크기를 알려고 `du`를 돌리지 마세요. 큰 트리의 `du`는 파일 서버를 모든 사람에게 느리게 만듭니다.
  사용량은 `usage storage`가 바로 보여 줍니다.
- 이 명령들은 모두 `--json`으로 결과를 내보낼 수 있어 스크립트와 AI 에이전트가 읽기 좋습니다.

## Slurm 기본 명령

### 노드와 자원

```bash
sinfo                               # 파티션별 요약
sinfo -N -l                         # 노드별 상세 (CPU, 메모리, 상태)
scontrol show node <노드 이름>       # 특정 노드의 할당, 여유 자원
```

### 큐

```bash
squeue                  # 전체
squeue --me             # 내 잡
squeue --me --start     # 대기 중인 잡의 예상 시작 시각 (추정)
squeue -j <JOBID> -o '%.18i %.10P %.20j %.2t %.10M %.6D %R'   # 한 잡의 상태와 대기 사유
scontrol show job <JOBID>                                    # 요청한 자원, 받은 노드, 대기 사유 전체
sinfo -R                # 중단 노드와 그 이유
scancel <JOBID>         # 잡 취소
```

| 상태 | 뜻 |
|---|---|
| `PD` | 대기 중. 이유는 `NODELIST(REASON)` 열에 나옵니다 |
| `R` | 실행 중 |
| `CG` | 끝나는 중 |
| `CD` | 정상 종료 |
| `F` | 0이 아닌 종료 코드로 실패 |
| `CA` | 취소됨 |
| `TO` | `--time`을 넘겨 끝남 |
| `OOM` | 받은 메모리를 넘겨 끝남 |
| `PR` | 선점됨. 배치 잡은 다시 큐로 돌아갑니다 |

대기 중인 잡을 취소하고 같은 잡을 다시 내지 마세요. 순서가 뒤로 밀릴 뿐 빨라지지 않습니다. 대기 사유와 대처는
[문제 해결](troubleshooting.md#pending)에 있습니다.

### 우선순위

```bash
sprio -l                # 대기 중인 잡의 우선순위 구성
sprio -j <JOBID> -l     # 특정 잡의 우선순위 구성
```

우선순위가 어떻게 정해지는지는 [Slurm 레퍼런스](../reference/slurm.md#priority)를 보세요.

### 끝난 잡 분석

```bash
sacct -j <JOBID> --format=JobID,JobName,State,Elapsed,AllocTRES%40,MaxRSS,ExitCode
sacct -S today -X --format=JobID,JobName,State,Elapsed
```

- `MaxRSS`로 실제 메모리 사용량을 보고 다음 잡의 요청량을 조정하세요.
- `seff <JOBID>`는 끝난 잡의 CPU 효율과 메모리 효율을 한 화면에 보여 줍니다. 받은 CPU를 대부분 놀렸다면 다음에는 CPU를 줄여 내세요.
- 실행 중인 잡의 사용량은 `sstat -j <JOBID>.batch --format=JobID,AveCPU,AveRSS,MaxRSS`로 봅니다.
- GPU를 얼마나 썼는지는 `usage gpu <JOBID>`로 봅니다. 로그인 노드에서 `nvidia-smi`로는 판단할 수 없습니다. 로그인 노드에는 GPU가 없습니다.
- `State`, `ExitCode`로 실패 원인을 추적합니다. -> [문제 해결](troubleshooting.md)

## 내 잡이 실행 중인 노드 { #nodes }

- `sq`: 내 잡의 **NODE(REASON)** 열에 나옵니다. 실행 중인 잡은 그 노드가, 대기 중인 잡은 대기 사유가 보입니다.
- `scontrol show job <JOBID>`: `NodeList`에 노드가, `AllocTRES`에 받은 GPU 수가 나옵니다.
- `usage gpu <JOBID>`: 잡이 실행된 노드와 GPU 수, 그 GPU의 사용률, 메모리, 전력을 보여 줍니다.

## 내 잡이 GPU를 잘 쓰는지 { #gpu }

노드에 들어가지 않고 보려면 `usage gpu <JOBID>`를 씁니다. 잡이 실행된 노드와 GPU 수, 그 GPU의 사용률, 메모리, 전력을
보여 줍니다. 실시간으로 보려면 잡이 실행 중인 노드에 들어갑니다. -> [컴퓨팅 노드 접속](../start/connect.md#compute-nodes)

```bash
ssh <노드 이름>          # 내 잡이 실행 중인 노드 (squeue --me 의 NODELIST)

# 그 안에서
nvidia-smi              # GPU 사용률, 메모리 (반복: watch -n1 nvidia-smi)
nvidia-smi dmon         # 시간축 GPU 모니터
htop                    # CPU, 메모리
```

- **GPU 사용률이 낮게 머물면** 데이터 로딩 병목일 수 있습니다. 데이터로더 워커 수를 늘리고, 데이터를 잡의 `/tmp`에 풀어
  두고, 묶음 포맷을 쓰세요. -> [스토리지](storage.md#io)
- **GPU 메모리가 거의 차지 않으면** 배치 크기를 키워 자원을 효율적으로 쓰세요.
- <!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->은 취소됩니다. -> [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](../policy/rules.md#gpu-idle)

## 웹 대시보드

클러스터의 노드, GPU, 잡, 스토리지 상태를 브라우저에서 그래프로 볼 수 있습니다. 잡을 내기 전에 지금 얼마나 바쁜지
가늠할 때 쓰세요.

<!-- BEGIN GENERATED: service:dashboard -->
대시보드 주소는 관리자에게 문의해 주세요.
<!-- END GENERATED: service:dashboard -->

## 더 읽기

- 잡이 실행되지 않을 때 -> [자주 묻는 질문과 문제 해결](troubleshooting.md)
- Slurm 개념 -> [Slurm 기초](../start/slurm-basics.md)
