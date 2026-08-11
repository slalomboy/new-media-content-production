# New Media Content Production Router

For individuals and teams that need a reusable Agent Skill workflow. This package addresses a concrete workflow problem and returns an auditable next step instead of claiming external completion.

**Current status:** `v0.1.0-alpha.1` is the first fixed source version. No GitHub Release is provided. **Next step:** install the fixed Tag, run one minimal invocation, and keep every external action behind human approval. [中文主入口](README.md).

## Problem and result

- 识别任务起点
- 路由到选题、写作、视频或复盘阶段
- 输出阶段状态与下一人工确认点

## Installation

Install the fixed Tag: `git clone --branch v0.1.0-alpha.1 --depth 1 https://github.com/slalomboy/new-media-content-production.git`. Install the repository root as a Skill.

## First use

Invoke it with the example in [Quickstart](docs/en/quickstart.md).

## Workflow

The Skill confirms the input and authorization boundary, selects the minimum capability, produces a local reviewable result, and stops before any external action.

## Verified scope

The repository structure, fixed version, required paths, temporary-directory installation, bilingual facts, license, and sensitive-data boundary are covered by deterministic checks.

## Limitations

- 不自动发布内容
- 不操作账号、预算或权限
- 不把内部素材与客户数据打进公开包

## Version, license, and provenance

- Version: `v0.1.0-alpha.1`.
- License: [`Apache-2.0`](LICENSE), explicitly selected by the owner.
- Provenance: a public-light rewrite of an internally developed Dalin AI Works capability. Private paths, credentials, customer data, and internal control planes are excluded.
- Status: `PUBLICATION_AUTHORIZED_PENDING_REMOTE_VERIFICATION`.

[中文主入口](README.md) · [English docs](docs/en/README.md) · [License record](LICENSE-DECISION.md)
