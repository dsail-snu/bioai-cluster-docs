# bioai-cluster-docs

[English](README.md) | **한국어**

서울대학교 BioAI 클러스터 `bioai-cluster`의 사용 가이드입니다. 모든 페이지는 한국어로 씁니다.

## 저장소 내용

| 경로 | 내용 |
|---|---|
| `docs/` | 페이지: 시작하기, 규정, 가이드, 레퍼런스, 도움말 |
| `snippets/` | 여러 페이지가 함께 쓰는 글 |
| `data/site.json` | 클러스터의 숫자와 한도. 클러스터 설정에서 만듦 |
| `zensical.toml` | 사이트의 메뉴와 설정 |

## 관련 저장소

| 저장소 | 내용 |
|---|---|
| [deepops](https://github.com/12kimih/deepops) | 클러스터를 설정하고 이 사이트를 검사, 빌드하는 도구 |
| bioai-cluster-docs | 이 저장소 |

## 미리 보기

```bash
git clone https://github.com/dsail-snu/bioai-cluster-docs.git
cd bioai-cluster-docs
uv sync
uv run zensical serve
```

## 글쓰기

모든 페이지는 클러스터 사용 가이드들이 함께 지키는 [작성 규칙](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site-writing.md)을 따릅니다. 검사는 한 번 설치하면 커밋할 때마다 실행됩니다.

```bash
uv run pre-commit install
git config --add deepops.sensitivePatterns <sensitive-patterns>  # 관리자만
uv run pre-commit run --all-files
```

숫자와 한도는 직접 쓰지 않습니다. 클러스터 설정의 값을 바꾼 뒤, 그 설정을 둔 DeepOps 체크아웃에서 다시 만듭니다.

```bash
uv run scripts/docs/site_facts.py --public <path to bioai-cluster-docs>/data/site.json
```

## 게시

`main`에 push하면 모든 검사를 거쳐 GitHub Pages로 게시됩니다. 사이트의 구성은 [사용자 문서 사이트](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site.md)에 설명되어 있습니다.
