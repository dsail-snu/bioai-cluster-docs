# bioai-cluster-docs

**English** | [한국어](README.ko.md)

The user guide of `bioai-cluster`, the BioAI cluster. Its pages are in Korean.

## What is here

| Path | Contents |
|---|---|
| `docs/` | The pages: getting started, rules, guides, reference and help |
| `snippets/` | Text several pages share |
| `slack/` | The Slack channels' guides the cluster bot posts |
| `data/site.json` | The cluster's numbers and limits, made from its configuration |
| `zensical.toml` | The site's menu and settings |

## Repositories

| Repository | Contents | Visibility |
|---|---|---|
| [deepops](https://github.com/12kimih/deepops) | What sets up the cluster, and the tools that check and build this site | Public |
| The cluster's configuration | The settings the numbers here are made from, for administrators | Private |
| bioai-cluster-docs | This repository | Public |

## Preview

In a clone of this repository:

```bash
uv sync
uv run zensical serve
```

## Writing

Every page follows the [writing rules](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site-writing.md) all cluster guides share. Install the checks once; they run on every commit:

```bash
uv run pre-commit install
git config --add deepops.sensitivePatterns <sensitive-patterns>  # administrators only
uv run pre-commit run --all-files
```

Never write a number or a limit by hand. Change the setting in the cluster's configuration, then write the facts again from a DeepOps checkout of it:

```bash
uv run scripts/docs/site_facts.py --public <path to bioai-cluster-docs>/data/site.json
```

## Publishing

A push to `main` runs every check and then publishes the site with GitHub Pages. [A cluster's user docs site](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site.md) explains how the site is put together.

## Documentation

| Guide | For |
|---|---|
| [BioAI cluster user guide](https://dsail-snu.github.io/bioai-cluster-docs/) | People who use the cluster |
| [Writing rules](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site-writing.md) | People who write its pages |
| [A cluster's user docs site](https://github.com/12kimih/deepops/blob/main/docs/deepops/docs-site.md) | How the site is built and checked |

This README is written by the docs-site hook from the site's own settings.
