# BioAI 클러스터 사용 가이드

<!-- BEGIN GENERATED: name:title_ko -->BioAI 클러스터<!-- END GENERATED: name:title_ko -->를 처음 쓰는 사람도 따라 할 수 있도록 만든 사용 가이드입니다. 이 클러스터에서는 여러 사람이 CPU 노드와
GPU 노드를 나눠 씁니다. 자원은 [Slurm](https://slurm.schedmd.com/)이 나눠 줍니다.
핵심은 이것입니다. 컴퓨팅 노드에 직접 접속해서 계산을 돌리지 않습니다. **Slurm에 잡을 제출하면, Slurm이 빈 자원을 찾아
할당하고 실행해 줍니다.**

!!! warning "반드시 먼저 읽으세요"
    [사용 규정](policy/rules.md)을 가장 먼저 읽어 주세요. 규정에 어긋난 잡과 프로세스는 따로 알리지 않고 자동으로 멈춥니다.

## 클러스터를 한 문장으로

**로그인 노드에 SSH로 접속 -> 코드와 데이터를 준비 -> `sbatch`로 잡을 제출 -> Slurm이 빈 컴퓨팅 노드에서 실행.**

```text
  나 --SSH-->  로그인 노드
                 - 코드 편집, 가벼운 작업, 잡 제출 (sbatch)
                 - GPU 없음. 무거운 계산 금지 (사람마다 자원 한도)
                      |
                      |  sbatch (잡 제출)
                      v
               [ Slurm 스케줄러 ]  --할당-->  컴퓨팅 노드 (CPU 노드, GPU 노드)
                                              - 실제 계산이 실행되는 곳

  공유 스토리지: /home (개인 홈), /data (큰 데이터). 모든 노드에서 같은 경로
```

| 구분 | 역할 | 접속 방법 |
|------|------|-----------|
| **로그인 노드** | 접속해서 코드를 짜고 잡을 제출하는 곳. GPU 없음 | SSH로 직접 접속 |
| **컴퓨팅 노드** | 실제 계산이 실행되는 곳 | `sbatch`로 잡을 내서 사용. SSH는 **내 잡이 실행 중인 노드에만** |

스토리지 구성과 어디에 무엇을 둘지는 [스토리지와 데이터](guide/storage.md)를 보세요.

## 처음이라면

아래 순서대로 읽으면 됩니다.

<!-- BEGIN GENERATED: section:start -->
- [접속하기](start/connect.md): 클러스터 계정을 처음 받았을 때 해야 할 것들입니다.
- [첫 잡 제출하기](start/first-job.md): 모든 계산은 `sbatch`로 제출하는 배치 잡으로 합니다.
- [Slurm 기초](start/slurm-basics.md): Slurm을 한 번도 써 보지 않은 사람을 위한 문서입니다.
<!-- END GENERATED: section:start -->

더 깊이 들어가려면 [잡 레시피](guide/job-recipes.md)와 [Slurm 레퍼런스](reference/slurm.md)로 넘어가세요.

## 꼭 기억할 다섯 가지

1. **모든 계산은 `sbatch`로 제출하는 배치 잡으로 합니다.** 대화형 잡(`salloc`, 로그인 노드에서 바로 실행하는 `srun`)은
   제출할 때 거부됩니다. -> [잡 제출 규칙](policy/rules.md#jobs)
2. **GPU 잡은 GPU 종류와 수만 적습니다(`--gres=gpu:h100:4`). 파티션마다 정해진 GPU 수로만 받습니다.** -> [GPU 잡](start/first-job.md#gpu)
3. **GPU를 놀리는 잡은 취소됩니다.** -> [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](policy/rules.md#gpu-idle)
4. **무거운 작업은 로그인 노드에서 돌리지 마세요.** 로그인 노드에는 사람마다 자원 한도가 있습니다. -> [로그인 노드 한도](policy/rules.md#login)
5. **`--time`을 현실적으로 적으세요.** 짧을수록 빈틈에 먼저 들어가 빨리 시작됩니다. -> [Backfill](reference/slurm.md#backfill)

## 도움이 필요하면

- 규정: [사용 규정](policy/rules.md)
- 막혔을 때: [자주 묻는 질문과 문제 해결](guide/troubleshooting.md)
- 질문과 문의: [도움 받기](help.md)

AI 에이전트에게 줄 규칙 파일은 이 사이트의 `agents/AGENTS.md`, 사이트 전체의 요약은 `llms.txt`에 있습니다.

## 외부 참고 자료

- Slurm 공식 문서: <https://slurm.schedmd.com/documentation.html>
- Slurm 명령어 요약표: <https://slurm.schedmd.com/pdfs/summary.pdf>
