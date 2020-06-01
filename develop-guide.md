项目基本架构和主要组件的接口设计，参见 [开发计划](https://github.com/MamaShip/Observer/blob/master/dev_docs/plan.md)

自 Alpha 测试版本 Release 后，master 分支作为稳定发布分支已锁定。请基于 dev 分支进行开发。下一次版本发布时，会将 dev 分支统一合入 master。

提交 PR 前请尽量构建单元测试进行测试。测试代码允许一同提交上库（用于看护架构）。

为了版本发布时自动生成change log，请规范你的 commit 格式。参见：
[自动生成 change log](https://github.com/MamaShip/Observer/issues/47)