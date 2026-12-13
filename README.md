# bioai-cluster-docs

**English** | [한국어](README.ko.md)

The user guide of `bioai-cluster`, the BioAI GPU cluster of Seoul National University. Its pages are in Korean.

## What is here

| Path | Contents |
|---|---|
| `docs/` | The pages: getting started, guides, rules, help and notices |
| `snippets/` | Text several pages share |
| `data/site.json` | The cluster's numbers and limits, made from its configuration |
| `zensical.toml` | The site's menu and settings |

## Repositories

| Repository | Contents | Visibility |
|---|---|---|
| [deepops](https://github.com/12kimih/deepops) | What sets up the cluster, and the tools that check and build this site | Public |
| bioai-cluster-config | The cluster's settings | Private |
| bioai-cluster-docs | This repository | Public |

## Preview

```bash
git clone https://github.com/dsail-snu/bioai-cluster-docs.git
cd bioai-cluster-docs
uv sync
uv run zensical serve
```

## Writing

Every page follows the [writing rules](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site-writing.md) all cluster guides share. Install the checks once; they run on every commit:

```bash
uv run pre-commit install
git config deepops.sensitivePatterns <path to bioai-cluster-config/sensitive-patterns>
uv run pre-commit run --all-files
```

Never write a number or a limit by hand. Change the setting in the configuration repository, then write the facts again from DeepOps:

```bash
uv run scripts/docs/site_facts.py --public <path to bioai-cluster-docs>/data/site.json
```

## Publishing

A push to `main` runs every check and then publishes the site with GitHub Pages. [A cluster's user docs site](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site.md) explains how the site is put together.
