# BioAI 클러스터 사용 가이드

<!-- BEGIN GENERATED: name:title_ko -->BioAI 클러스터<!-- END GENERATED: name:title_ko --> 사용자를 위한 가이드입니다. 여러 사람이 CPU 노드와 GPU 노드를 함께 쓰고,
자원은 작업 스케줄러 [Slurm](https://slurm.schedmd.com/)이 할당합니다.

컴퓨팅 노드에 직접 접속해 계산을 실행하지 마세요. **잡을 제출하면 Slurm이 빈 자원을 찾아 할당하고 실행합니다.**

!!! info "먼저 읽어 주세요"
    클러스터를 쓰기 전에 [사용 규정](policy/rules.md)을 한 번 읽어 주세요. 규정에 맞지 않는 잡과 프로세스는 자동으로 종료됩니다.

## 사용 흐름 { #클러스터를-한-문장으로 }

**로그인 노드에 SSH 접속 -> 코드와 데이터 준비 -> `sbatch`로 잡 제출 -> Slurm이 컴퓨팅 노드에서 실행**

```text
  내 PC --SSH-->  로그인 노드
                   - 코드 편집, 가벼운 작업, 잡 제출 (sbatch)
                   - GPU 없음, 무거운 계산 금지 (사용자별 자원 한도)
                        |
                        |  sbatch (잡 제출)
                        v
                 [ Slurm 스케줄러 ]  --할당-->  컴퓨팅 노드 (CPU 노드, GPU 노드)
                                                - 계산 실행

  공유 스토리지: /home (개인 홈), /data (대용량 데이터). 모든 노드에서 같은 경로
```

| 구분 | 역할 | 접속 방법 |
|------|------|-----------|
| **로그인 노드** | 코드 작성과 잡 제출. GPU 없음 | SSH로 직접 접속 |
| **컴퓨팅 노드** | 계산 실행 | `sbatch`로 잡을 제출해 사용. SSH는 **내 잡이 실행 중인 노드에만** 가능 |

로그인 노드는 `login01`과 `login02` 두 대입니다. 허브는 관리자용 서버이므로 접속할 수 없습니다.
공간별 용도는 [스토리지와 데이터](guide/storage.md)를 참고하세요.

## 처음 사용할 때 { #처음이라면 }

아래 순서대로 읽어 주세요.

<!-- BEGIN GENERATED: section:start -->
- [접속하기](start/connect.md): 클러스터 계정을 받은 뒤 처음 접속하는 순서입니다.
- [첫 잡 제출하기](start/first-job.md): CPU 잡과 GPU 잡을 `sbatch`로 제출하고 결과를 확인하는 방법입니다.
- [Slurm 기초](start/slurm-basics.md): Slurm을 처음 쓰는 사람을 위해 기본 개념과 명령을 실습과 함께 설명합니다.
<!-- END GENERATED: section:start -->

자세한 내용은 [잡 레시피](guide/job-recipes.md)와 [Slurm 레퍼런스](reference/slurm.md)에 있습니다.

## 핵심 다섯 가지 { #꼭-기억할-다섯-가지 }

1. **모든 계산은 `sbatch`로 제출하는 배치 잡으로 실행하세요.** 대화형 잡(`salloc`, 로그인 노드에서 직접 실행하는 `srun`)은
   제출할 때 거부됩니다. -> [잡 제출 규칙](policy/rules.md#jobs)
2. **GPU 잡에는 GPU 종류와 수만 지정하세요(`--gres=gpu:h100:4`).** 요청할 수 있는 GPU 수는 파티션마다 정해져 있습니다. -> [GPU 잡](start/first-job.md#gpu)
3. **할당받은 GPU는 모두 쓰세요.** 한 장이라도 쓰지 않으면 잡이 자동으로 취소됩니다. -> [<!-- BEGIN GENERATED: term:idle_job -->GPU 유휴 잡<!-- END GENERATED: term:idle_job -->](policy/rules.md#gpu-idle)
4. **로그인 노드에서 무거운 작업을 실행하지 마세요.** 로그인 노드에는 사용자별 자원 한도가 있습니다. -> [로그인 노드 한도](policy/rules.md#login)
5. **`--time`은 실제 소요 시간에 가깝게 지정하세요.** 짧은 잡일수록 빈자리에 먼저 들어가 일찍 시작합니다. -> [Backfill](reference/slurm.md#backfill)

## 도움말 { #도움이-필요하면 }

- 규정: [사용 규정](policy/rules.md)
- 문제 해결: [자주 묻는 질문과 문제 해결](guide/troubleshooting.md)
- 질문과 문의: [도움 받기](help.md)

AI 에이전트용 규칙 파일은 이 사이트의 `agents/AGENTS.md`, 문서 목차는 `llms.txt`에 있습니다.

## 외부 참고 자료

- Slurm 공식 문서: <https://slurm.schedmd.com/documentation.html>
- Slurm 명령어 요약표: <https://slurm.schedmd.com/pdfs/summary.pdf>
