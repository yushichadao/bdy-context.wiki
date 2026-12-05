# 常见问题


## 2026-12-05 常见问题更新

问：为什么积分数字和以前不一样？
答：12.5 修正了 CodeBuddy 的积分口径。现在按每轮全部模型调用的 `rawUsage.credit` 汇总，free 额度的 `original_credit` 记 0，结果与官网 plans-usage 一致；不是数值无故变化，而是旧算法同时存在低估和高估。

问：为什么下载后多了技能包？
答：绿色包解压即用；技能包 `bdy-context-skill-bootstrap-v0.90.5.zip` 是给技能市场或本地 skills 目录用的安装入口，首次使用时自动下载并校验 v0.90.1 绿色包，装好后不需要 Node / npm / Python。

问：提示“拒绝访问”或计划任务未注册怎么办？
答：五个 `.bat` 必须以管理员身份运行，UAC 弹窗要点确认。拒绝提权时安装和保活会失败，看板仍可用 `open` 手动打开。中文目录的乱码问题已在 12.5 修复。

问：更新角标说无法连接怎么办？
答：12.5 起更新检查先看自有服务器 `cub3d-editor.cn/bdy-context/`，不可达才回退 GitHub。两个源都无法连接时才会提示失败，并可手动从官网或 Release 下载。

## 这是 dsh-context 官方版本吗？

不是。它是 dsh-context 项目的移植版，由 yushichadao 维护。版本号随上游发布同步，但不表示上游背书。上游版权归 bowenliang123，采用 Apache-2.0。

## 支持哪些系统？

只支持 Windows 桌面上的 WorkBuddy / CodeBuddy。不支持 macOS、Linux 或纯浏览器部署。

## 数据会上传吗？

不会。会话、文件、命令、凭据只在本机处理。唯一出站请求是余额查询；会话正文、Token、Cookie、本机路径不会上传到外部服务器。

## 为什么有些会话目录扫不到？

扫描目录由程序从产品配置和会话库解析，不猜目录、不全盘搜索。装技能前就已改走且产品不留痕的旧目录无法自动恢复，需要在 `session-roots.txt` 里显式补充。该文件含本机路径，已被 .gitignore 排除。

## 为什么积分显示不可用？

可能是凭证不可读、接口拒绝、跨账号快照被拒或网络不可达。看板不会编造数字。真实原因在失败原因里，不会笼统写成“未登录”。

## 怎么更新？

到 https://github.com/yushichadao/bdy-context/releases/latest 下载新绿色包解压替换。仓库内 `bin/lib/update-check.mjs` 会检查本仓库 releases/latest，插件信息卡显示更新角标。

## 为什么没有某个上游功能？

系统提示词前后缀、服务端增量、右侧栏 Context 面板等依赖 DeepSeek Harness 的能力没有移植。完整边界见仓库 `docs/EDGE-CASES.md`。

返回 [Wiki 首页](Home)。
