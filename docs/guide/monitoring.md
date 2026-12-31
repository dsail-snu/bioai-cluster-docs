# 모니터링과 상태 확인

클러스터의 남은 자원, 내 한도와 사용량, 잡의 자원 사용률을 확인하는 방법입니다.

## 자원 현황 한눈에 보기: `sq` { #sq }

`sq`를 실행하면 큐에 있는 모든 사용자의 잡과 파티션별로 남은 CPU, 메모리, GPU가 나옵니다. 시스템이 쓰는 자원은 빼고
잡이 실제로 요청할 수 있는 자원만 표시합니다.

```bash
sq              # 큐 전체와 파티션별 남은 자원
sq -m           # 내 잡만
sq -a           # 사용자별 사용 자원과 CPU 노드별 상태까지 모두
sq -U           # 사용자별 사용 자원
sq -W           # 대기 사유
sq --help       # 전체 옵션
```

- 자원 표의 각 칸은 `사용/전체`입니다.
- 노드 상태(`STATE`)는 `idle`(비어 있음), `mix`(일부 사용 중), `alloc`(모두 사용 중), `drain`(새 잡 중단),
  `down`(사용 불가), `maint`(점검 중)로 표시됩니다. 새 잡을 받지 않는 노드는 빨간색입니다.
- Slurm의 전체 상태(`mixed+drain` 등)는 `sq --detail`로 확인합니다.
- 대기 중인 잡에는 Slurm의 대기 사유(`(Priority)`, `(Resources)` 등)가 표시됩니다. -> [대기 사유별 대처](troubleshooting.md#pending)

## 내 자원 한도: `qos` { #qos }

`sq`는 클러스터에 남은 자원을, `qos`는 **내 한도와 사용량**을 보여 줍니다.
자원이 남아 있는데도 내 잡이 `(QOSMaxLicensePerUser)` 같은 사유로 대기 중이라면 `qos`로 한도를 확인하세요.

```bash
qos         # QoS별 내 사용량과 한도, 최대 실행 시간, 우선순위, 선점 관계
qos -m      # 내가 쓸 수 있는 QoS만
qos --help  # 전체 옵션
```

`RUNNING`, `CPU`, GPU 종류 열은 **내 사용량/한도**입니다. `RUNNING`이 `0/1`이면 GPU 잡을 동시에 1개까지 실행할 수 있고, 실행 중인 GPU 잡은 없다는 뜻입니다.
한도가 없으면 `-`로 나옵니다. 제출한 잡 수는 `usage submit`으로 확인하세요.
QoS의 개념은 [Slurm 레퍼런스](../reference/slurm.md#qos)를 참고하세요.

## 규칙별 내 현황: `usage` { #usage }

`usage`로 클러스터의 모든 규칙과 한도에 대한 내 현황을 확인하세요. 스토리지 용량과 파일 수, 로그인 노드의 자원과 `/tmp`, QoS별 실행 자원, 제출한 잡 수가 한도와 함께 나옵니다. 한도에 가까우면 노란색, 초과하면 빨간색으로 나옵니다.

<!-- BEGIN GENERATED: commands:table -->
| 명령 | 내용 |
|---|---|
| `qos` | QoS마다 사용량과 한도, 선점 관계 |
| `sq` | 큐, 사용자별 사용 자원, 파티션별 남은 자원 |
| `usage` | 모든 규칙과 한도별 내 현황 |
| `usage gpu` | 실행 중이거나 종료된 잡의 GPU 사용률, SM 활동, 메모리, 전력 |
| `usage storage` | 내 사용량과 파일 수, 경고 수준과 한도 |
| `usage io` | 공유 스토리지 I/O 점유율, 내 잡과 로그인 노드 세션의 I/O, 과다 점유 여부 |
| `usage submit` | 실행 자원 한도, 제출 잡 한도, 새 잡 거부 여부와 이유 |
| `usage login-node` | 이 로그인 노드의 내 CPU, 메모리, 프로세스 수, /tmp 사용량과 사용자별 한도 |
| `usage actions` | 최근 규칙이 내게 한 자동 조치 |
<!-- END GENERATED: commands:table -->

```bash
usage                 # 모든 규칙의 내 현황
usage gpu <JOBID>     # 잡의 실제 GPU 사용률
usage storage         # /home, /data의 내 용량과 파일 수, 한도
usage io              # 내 잡과 로그인 노드 세션이 읽고 쓴 양
usage submit          # 실행 중인 자원과 제출한 잡 수, 새 잡 제출 가능 여부
usage login-node      # 이 로그인 노드의 내 CPU, 메모리, 프로세스 수, /tmp 사용량
usage -h              # 전체 하위 명령과 옵션
```

- 잡 제출이 거부되거나 대기가 길어지면 먼저 `usage submit`과 `qos`를 확인하세요.
- 용량과 파일 수는 `du`가 아니라 `usage storage`로 확인하세요. 공유 스토리지에서는 `du`를 쓰지 않습니다. -> [무거운 파일 작업 피하기](storage.md#io)
- 스크립트나 AI 에이전트에서 결과를 읽을 때는 `--json`을 붙이세요. 위의 모든 명령에 쓸 수 있습니다.

## Slurm 기본 명령

### 노드와 자원

```bash
sinfo                               # 파티션별 요약
sinfo -N -l                         # 노드별 CPU, 메모리, 상태
scontrol show node <노드 이름>       # 특정 노드의 할당된 자원과 남은 자원
```

### 큐

```bash
squeue                  # 모든 잡
squeue --me             # 내 잡
squeue --me --start     # 대기 중인 잡의 예상 시작 시각
squeue -j <JOBID> -o '%.18i %.10P %.20j %.2t %.10M %.6D %R'   # 한 잡의 상태와 대기 사유
scontrol show job <JOBID>                                    # 요청 자원, 할당 노드, 대기 사유
sinfo -R                # 사용할 수 없는 노드와 이유
scancel <JOBID>         # 잡 취소
```

| 상태 | 뜻 |
|---|---|
| `PD` | 대기 중. 사유는 `NODELIST(REASON)` 열에 표시 |
| `R` | 실행 중 |
| `CG` | 종료 처리 중 |
| `CD` | 정상 종료 |
| `F` | 실패(종료 코드가 0이 아님) |
| `CA` | 취소 |
| `TO` | `--time` 초과로 종료 |
| `OOM` | 할당받은 메모리 초과로 종료 |
| `PR` | 선점. 배치 잡은 다시 큐에서 대기 |

대기 중인 잡을 취소했다가 다시 제출해도 더 빨리 시작하지 않고, 순서만 뒤로 밀립니다. 사유별 대처는
[문제 해결](troubleshooting.md#pending)을 참고하세요.

### 우선순위

```bash
sprio -l                # 대기 중인 모든 잡의 우선순위 구성
sprio -j <JOBID> -l     # 특정 잡의 우선순위 구성
```

우선순위를 정하는 기준은 [Slurm 레퍼런스](../reference/slurm.md#priority)를 참고하세요.

### 끝난 잡 분석

```bash
sacct -j <JOBID> --format=JobID,JobName,State,Elapsed,AllocTRES%40,MaxRSS,ExitCode
sacct -S today -X --format=JobID,JobName,State,Elapsed
```

- **실패 원인**: `State`와 `ExitCode`를 확인하세요. -> [문제 해결](troubleshooting.md)
- **메모리 사용량**: `MaxRSS`를 보고 다음 잡의 요청량을 조정하세요.
- **CPU와 메모리 효율**: `seff <JOBID>`로 확인하세요. CPU 효율이 낮으면 다음에는 CPU를 더 적게 요청하세요.
- **GPU 사용률**: `usage gpu <JOBID>`로 확인하세요.
- **실행 중인 잡의 사용량**: `sstat -j <JOBID>.batch --format=JobID,AveCPU,AveRSS,MaxRSS`로 확인하세요.

## 내 잡이 실행 중인 노드 { #nodes }

| 명령 | 볼 수 있는 내용 |
|---|---|
| `sq` | 실행 중인 잡의 노드, 대기 중인 잡의 대기 사유(`NODE(REASON)` 열) |
| `scontrol show job <JOBID>` | 실행 중인 노드(`NodeList`), 할당받은 GPU 수(`AllocTRES`) |
| `usage gpu <JOBID>` | 잡이 실행된 노드와 GPU 수, GPU의 사용률, 메모리, 전력 |

## 내 잡의 GPU 사용률 { #gpu }

로그인 노드에서는 `usage gpu <JOBID>`로 확인하세요. 실시간으로 보고 싶으면 잡이 실행 중인 노드에 접속하세요. -> [컴퓨팅 노드 접속](../start/connect.md#compute-nodes)

```bash
ssh <노드 이름>          # 내 잡이 실행 중인 노드 (squeue --me의 NODELIST)

# 접속한 노드에서
nvidia-smi              # GPU 사용률, 메모리 (반복: watch -n1 nvidia-smi)
nvidia-smi dmon         # GPU 상태를 시간순으로 계속 출력
htop                    # CPU, 메모리
```

- **GPU 사용률이 계속 낮을 때**: 데이터를 읽는 속도가 느린 탓일 수 있습니다. 데이터로더 워커 수를 늘리고, 묶음 파일로 만든 데이터를 잡의
  `/tmp`에 풀어서 쓰세요. -> [공유 스토리지 I/O 줄이기](storage.md#io)
- **GPU 메모리가 많이 남을 때**: 배치 크기를 키우세요.
- **할당받은 GPU 중 한 장이라도 쓰지 않을 때**: 잡이 자동으로 취소됩니다. -> [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](../policy/rules.md#gpu-idle)

## 웹 대시보드

노드, GPU, 잡, 스토리지의 상태를 브라우저에서 그래프로 볼 수 있습니다.

<!-- BEGIN GENERATED: service:dashboard -->
대시보드(Grafana)는 브라우저에서 클러스터 계정(아이디와 비밀번호)으로 로그인해 볼 수 있습니다. 대시보드 주소는 로그인 노드에 접속하면 나오는 배너의 `dashboard` 줄에 있습니다.
<!-- END GENERATED: service:dashboard -->

배너를 다시 보려면 로그인 노드에서 `cat /etc/motd.d/*`를 실행하세요. -> [로그인 배너](../start/connect.md#banner)

<!-- BEGIN GENERATED: service:dashboards -->
- **Cluster > Cluster overview**: 클러스터 전체를 한 화면에: 호스트, 열린 알림, GPU 할당률과 사용률, 잡, 디스크 사용률.
- **Nodes > GPU node**: GPU 노드 한 대의 GPU(사용률, 메모리, 온도, 전력), CPU, 메모리, 디스크, 네트워크. 노드는 위쪽의 **hostname**에서 선택합니다.
- **Nodes > Node details**: 모든 호스트의 자세한 수치(CPU, 메모리, 디스크, 네트워크). 호스트는 위쪽의 **nodename**에서 선택합니다.
- **Slurm > Slurm scheduler**: 클러스터 전체의 노드 상태, 사용 중인 CPU와 GPU, 실행 중인 잡과 대기 중인 잡.
- **Slurm > GPU allocation**: GPU별 현재 사용자와 잡(**Allocations now**), 잡별 GPU 사용률과 메모리, 사용자별, 팀별 할당. 내 잡이 실행 중인 노드와 GPU도 여기서 확인할 수 있습니다.
- **Storage > Disks**: 노드별 디스크의 사용자별 읽기와 쓰기(Slurm 잡 밖의 로그인), I/O 대기 시간.
- **Storage > Storage by person**: 사용자 한 명의 파일시스템별 사용량과 파일 수(경고 수준과 한도), 잡과 로그인의 I/O 추이. 값은 `usage storage`와 같습니다. 사용자는 위쪽의 **user**에서 선택합니다.
- **Storage > Shared filesystems**: 공유 파일시스템(NFS, Storage Scale)의 잡별, 사용자별, 노드별 읽기와 쓰기, 파일 열기, 조회, 생성 횟수와 소요 시간. 파일시스템은 위쪽의 **Filesystem**에서 선택합니다.
<!-- END GENERATED: service:dashboards -->

## 더 읽기

- 잡이 실행되지 않을 때: [자주 묻는 질문과 문제 해결](troubleshooting.md)
- Slurm 개념: [Slurm 기초](../start/slurm-basics.md)
