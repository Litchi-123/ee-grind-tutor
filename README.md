# ee-grind-tutor

面向电路分析、模拟电子与数字电子的导师技能，附两个无需构建的独立 HTML 演示。适用于支持 Agent Skills 的 Codex 和 Antigravity。

An electrical engineering tutor skill with two self-contained browser demos. Adapted from dsh-Grind; distributed under the MIT License.

## 教学方式

- **摸底定位**：用实际作答找到起点，不把自评分当成已掌握。
- **先预测再揭晓**：遇到波形或特性曲线，先等待学生预测，再解释结果。
- **费曼反讲**：学完请学生用自己的话解释，逐项指出正确、含糊和遗漏之处。
- **间隔复习**：使用 1／3／7／14／30 天档位；首次作答后安排次日复习，答错回到次日，跳过不推进。

## 安装到 Codex / Antigravity

推荐安装到需要学习的**目标工作区**。两端共用以下工作区结构；不要只复制 `SKILL.md` 而漏掉引用和许可文件：

```text
<workspace>/
└─ .agents/skills/ee-grind-tutor/
   ├─ SKILL.md
   ├─ references/02-whiteboard-protocol.schema.json
   ├─ LICENSE
   └─ NOTICE
```

1. 创建目标技能目录；如已存在，先备份，再合并更新。
2. 从本仓库复制 `SKILL.md`、整个 `references/`、`LICENSE` 和 `NOTICE` 到上述目录。`demos/` 可单独打开，不是技能运行依赖。
3. 在目标工作区开始新会话。Codex 可输入 `$ee-grind-tutor`，两端都可直接请求“使用 ee-grind-tutor，带我学 RC 一阶电路零状态响应”。
4. 如果客户端尚未发现技能，重新打开工作区或重启客户端，并确认目录层级和文件名大小写。

工作区技能路径依据：[Codex 技能文档](https://learn.chatgpt.com/docs/build-skills) · [Antigravity 技能文档](https://antigravity.google/docs/skills/)。客户端版本和权限仍会影响实际加载；本仓库不包含客户端插件或宿主配置。

技能默认用 Markdown 对话教学；需要结构化白板数据时才读取 Schema。模型和本地工具由运行技能的客户端提供，技能本身不附带模型服务。

## 两个 Demo

| Demo | 功能 | 在线体验 | 源码 / 下载 |
| --- | --- | --- | --- |
| 画圈定位 | 在示例电路与便签上画圈，查看定位结果、Circled JSON 和追问上下文 | [在线打开](https://litchi-123.github.io/ee-grind-tutor/demos/canvas-circle-query.html) | [canvas-circle-query.html](demos/canvas-circle-query.html) |
| 预测叠图 | 手绘曲线，与 RC／二极管计算曲线比较；可调参数，不对预测打分 | [在线打开](https://litchi-123.github.io/ee-grind-tutor/demos/sketch-predict-overlay.html) | [sketch-predict-overlay.html](demos/sketch-predict-overlay.html) |

**在线使用：**本仓库已启用 GitHub Pages，可直接点击打开：

- [画圈定位（Circled）](https://litchi-123.github.io/ee-grind-tutor/demos/canvas-circle-query.html)
- [预测叠图（RC / 二极管）](https://litchi-123.github.io/ee-grind-tutor/demos/sketch-predict-overlay.html)

如需自行托管，可将整个目录部署到 GitHub Pages 或其他静态托管服务，保留 `demos/` 路径即可（GitHub 源码预览页不会直接运行 HTML）。

**本地使用：**下载后用浏览器打开任意 HTML。也可在仓库根目录启动本地静态服务器：

```sh
python -m http.server 8000 --bind 127.0.0.1
```

启动后访问 [画圈定位](http://127.0.0.1:8000/demos/canvas-circle-query.html) 或 [预测叠图](http://127.0.0.1:8000/demos/sketch-predict-overlay.html)。用完在终端按 Ctrl+C 停止服务器。

两个演示均内联 HTML、CSS 和 JavaScript，不需要 npm、后端或第三方脚本。画圈演示只展示拟交给模型的上下文，不实际调用模型；两个演示也不自动保存学习记录。页面中的上游源码链接只在点击时访问 GitHub。

## 学习数据与隐私

技能使用目标工作区中的 `.agents/study/ee-grind-tutor.json` 保存复习队列、错题、反讲和进度，首次产生真实记录时才创建。请在目标工作区根目录的 `.gitignore` 中加入 `/.agents/study/`；本仓库已包含此忽略规则。公开发布仍应使用文件白名单。

本包不含任何真实学习记录。技能中的学生发言、作答和复习 JSON 均为虚构示例，不应直接写入真实记录。会话内容如何传给模型，取决于你所用客户端及模型服务的设置；本技能不承诺所有会话内容只留在本地。

## 来源、致谢与许可

教学流程、部分协议约束与演示算法改编自 [SenmuuuuW/dsh-Grind](https://github.com/SenmuuuuW/dsh-Grind)，依据提交 [ff0679d92e2ecdbf5601ffb42184764bc71668f2](https://github.com/SenmuuuuW/dsh-Grind/tree/ff0679d92e2ecdbf5601ffb42184764bc71668f2)（包版本 0.5.2）。

本项目将相关内容整理为电学导师技能和独立 HTML 演示，移除了 DSH／Cordis 宿主绑定，调整了本地记录方式和复习日期计算，并将上游出处固定到上述提交。详细文件来源和修改说明见 [NOTICE](NOTICE)。

Copyright (c) 2026 SenmuuuuW  
Copyright (c) 2026 Litchi-123 (modifications and standalone demos)

本仓库的技能文本、协议与演示代码采用 [MIT 许可证](LICENSE)。安装或再分发时保留版权和完整许可声明；两个独立 HTML 已内嵌相同声明。本项目不是上游原版，不表示获得上游作者或 DeepSeek 的官方背书。

本仓库不包含上游导师形象、插画、实验器材图片、音色模型、字体或第三方打包组件。这些资源不因本项目采用 MIT 而获得 MIT 授权；上游素材边界见固定版本的 [NOTICE](https://github.com/SenmuuuuW/dsh-Grind/blob/ff0679d92e2ecdbf5601ffb42184764bc71668f2/NOTICE)。
