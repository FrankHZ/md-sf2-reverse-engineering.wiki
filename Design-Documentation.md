# Design Documentation

> 本页和关联镜像固定到主仓 commit
> [`65d9aee7`](https://github.com/FrankHZ/md-sf2-reverse-engineering/commit/65d9aee70e3a6894fc9ac22e17b0fa97cc89ddc0)。
> 主仓文件与自动门禁始终是唯一权威源。

## 试点镜像

| 页面 | 类型 | 用途 |
| --- | --- | --- |
| [[Map Exploration Contract]] | Layer C contract | 查看一个大型、证据绑定、实现无关的子系统合同在 Wiki 中的可读性 |
| [[Map3 Battle01 Readiness]] | Layer B synthesis | 查看跨系统依赖、产品决定、Unknown 与验收矩阵在 Wiki 中的可读性 |

镜像正文保留原文，只把相对链接固定回生成时的主仓 commit。页面顶部附有 canonical source。

## 完整主仓导航

- [Design 根目录](https://github.com/FrankHZ/md-sf2-reverse-engineering/tree/65d9aee70e3a6894fc9ac22e17b0fa97cc89ddc0/docs/design)
- [Contracts](https://github.com/FrankHZ/md-sf2-reverse-engineering/tree/65d9aee70e3a6894fc9ac22e17b0fa97cc89ddc0/docs/design/contracts)
- [Synthesis](https://github.com/FrankHZ/md-sf2-reverse-engineering/tree/65d9aee70e3a6894fc9ac22e17b0fa97cc89ddc0/docs/design/synthesis)
- [中文镜像](https://github.com/FrankHZ/md-sf2-reverse-engineering/tree/65d9aee70e3a6894fc9ac22e17b0fa97cc89ddc0/docs/design/zh-CN)
- [Decisions / ADRs](https://github.com/FrankHZ/md-sf2-reverse-engineering/tree/65d9aee70e3a6894fc9ac22e17b0fa97cc89ddc0/docs/decisions)
- [Documentation Roadmap](https://github.com/FrankHZ/md-sf2-reverse-engineering/blob/65d9aee70e3a6894fc9ac22e17b0fa97cc89ddc0/docs/design/documentation-roadmap.md)
- [Glossary](https://github.com/FrankHZ/md-sf2-reverse-engineering/blob/65d9aee70e3a6894fc9ac22e17b0fa97cc89ddc0/docs/design/glossary.md)

## 为什么暂时不直接迁移

主仓中的 Design 路径参与证据注册、研究关联、翻译 hash、链接检查和 Public 门禁。Wiki
适合阅读，但不适合作为独立修改入口。试点采用单向发布模型：

`accepted main -> generated Wiki mirror`

Wiki 中发现的问题应回到主仓通过 PR 修正，再重新生成镜像。
