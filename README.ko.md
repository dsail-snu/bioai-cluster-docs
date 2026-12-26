# bioai-cluster-docs

[English](README.md) | **한국어**

BioAI 클러스터 `bioai-cluster`의 사용 가이드입니다. 페이지는 모두 한국어입니다.

## 저장소 내용

| 경로 | 내용 |
|---|---|
| `docs/` | 페이지: 시작하기, 규정, 가이드, 레퍼런스, 도움말 |
| `snippets/` | 여러 페이지가 공유하는 문구 |
| `slack/` | 클러스터 봇이 게시하는 Slack 채널 안내 |
| `data/site.json` | 클러스터의 수치와 한도(클러스터 설정에서 생성) |
| `zensical.toml` | 사이트 메뉴와 설정 |

## 관련 저장소

| 저장소 | 내용 | 공개 범위 |
|---|---|---|
| [deepops](https://github.com/12kimih/deepops) | 클러스터 설정 도구, 이 사이트의 검사와 빌드 도구 | 공개 |
| 클러스터 설정 | 이 사이트의 수치를 만드는 설정. 관리자용 | 비공개 |
| bioai-cluster-docs | 이 저장소 | 공개 |

## 미리 보기

저장소를 클론한 디렉터리에서 실행하세요.

```bash
uv sync
uv run zensical serve
```

## 글쓰기

페이지는 모든 클러스터 사용 가이드에 똑같이 적용하는 [작성 규칙](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site-writing.md)에 맞춰 씁니다. 검사 도구는 한 번만 설치해 두면 커밋할 때마다 자동으로 실행됩니다.

```bash
uv run pre-commit install
git config --add deepops.sensitivePatterns <sensitive-patterns>  # 관리자만
uv run pre-commit run --all-files
```

수치와 한도는 페이지에 직접 쓰지 않습니다. 클러스터 설정에서 값을 바꾼 뒤, 그 설정이 있는 DeepOps 체크아웃에서 아래 명령으로 다시 생성하세요.

```bash
uv run scripts/docs/site_facts.py --public <path to bioai-cluster-docs>/data/site.json
```

## 게시

`main`에 푸시하면 모든 검사를 거쳐 GitHub Pages에 게시됩니다. 사이트 구성은 [사용자 문서 사이트](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site.md)를 참고하세요.

## 문서

| 가이드 | 대상 |
|---|---|
| [BioAI 클러스터 사용 가이드](https://dsail-snu.github.io/bioai-cluster-docs/) | 클러스터 사용자 |
| [작성 규칙](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site-writing.md) | 페이지를 쓰는 사람 |
| [사용자 문서 사이트](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site.md) | 사이트의 빌드와 검사 방식 |

이 README는 docs-site 훅이 사이트 설정으로 생성합니다.
