# GitHub New Repository Toplist

一个用于发现近期新建热门开源项目的 Codex Skill。它会检索指定时间范围内创建的 GitHub 仓库，核验仓库及许可证状态，按照实时 Star 数排序，并输出便于阅读的 Top N 榜单。

## 能做什么

- 默认统计最近 30 天新建的 GitHub 仓库，也支持自定义日期范围。
- 默认输出 Star 数最高的 Top 10，也支持指定榜单数量。
- 排除 Fork、归档、禁用和不在统计窗口内的仓库。
- 检查 API 许可证信息、`LICENSE` 文件或 README 中的开源许可说明。
- 区分“公开仓库”和“开源项目”，避免仅凭 `public` 状态判断开源属性。
- 项目简介缺失时读取 README，并生成客观的一句话摘要。
- 记录统计窗口、时区和抓取时间，明确 Star 数是实时快照。
- 在定期运行中比较新上榜、跌出榜单、排名变化和 Star 增量。

## 工作流程

1. 根据用户要求确定日期窗口和榜单数量。
2. 使用 GitHub 仓库搜索获取超额候选项目。
3. 逐项核验仓库状态、创建日期和开源许可证。
4. 必要时读取项目 README 补充简介。
5. 使用最新 Star 数重新排序并生成表格。
6. 如果存在上次运行快照，补充榜单变化信息。

## 安装

将仓库克隆到 Codex 的个人技能目录：

```powershell
git clone https://github.com/feiyue2008/github-new-repo-toplist.git "$env:CODEX_HOME\skills\github-new-repo-toplist"
```

如果没有设置 `CODEX_HOME`，通常可以安装到：

```powershell
git clone https://github.com/feiyue2008/github-new-repo-toplist.git "$HOME\.codex\skills\github-new-repo-toplist"
```

安装后，在新的 Codex 任务中显式调用 `$github-new-repo-toplist`，或直接提出近期 GitHub 开源项目排行需求。

## 使用示例

```text
使用 $github-new-repo-toplist 获取最近 30 天新建的热门开源项目 Top 10。
```

```text
使用 $github-new-repo-toplist 查找 2026-08-01 至 2026-08-18 创建的项目，按 Star 排出前 20 名。
```

```text
使用 $github-new-repo-toplist 更新本周榜单，并告诉我哪些项目新上榜、排名上升或跌出前十。
```

## 默认规则

| 项目 | 默认值 |
|---|---|
| 时间范围 | 截止当前日期的最近 30 天 |
| 榜单数量 | Top 10 |
| 排序方式 | 当前 Star 数降序 |
| 仓库要求 | 公开、非 Fork、未归档、未禁用 |
| 开源要求 | 可验证的开源许可证或明确许可说明 |
| 简介来源 | GitHub 描述；缺失时读取 README |

## 输出内容

默认结果包含：

| 排名 | 项目名称 | 项目地址 | 简介 | Star | 创建日期 |
|---:|---|---|---|---:|---|

结果还会注明统计时间、日期窗口和筛选口径。Star 数会持续变化，因此不同时间运行得到的数值和排名可能不同。

## 仓库结构

```text
.
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

- `SKILL.md`：Skill 的触发描述和完整执行流程。
- `agents/openai.yaml`：Codex 技能列表使用的界面元数据。
- `README.md`：面向使用者的介绍和使用说明。

## 注意事项

- GitHub 的公开状态不等于开源许可；无法验证许可证的仓库不会被默认纳入榜单。
- GitHub 搜索可能受到 API 限流或不完整结果影响，Skill 会在发生此类情况时明确说明。
- 运行环境需要能够访问 GitHub 搜索、仓库元数据和 README 内容。
