# `eval-template-survey` — OPL Eval 轨道 A（共享问卷星式盲评）项目模板

本仓库为 OPL Eval **轨道 A（`opl-eval-core`）** 的开箱即用项目模板。无需编写前后端代码或维护服务器，只需维护 **2 个题库文件** 并在管理端导入受邀专家名单即可启动多中心双盲临床评测。

## 快速上手（4 步上线）

1. **基于本模板新建私有仓**：在目标 GitHub 组织下点击 **Use this template** 创建 **Private** 仓库 `<org>/eval-<slug>`（`<slug>` 须匹配 `^[a-z][a-z0-9-]{2,31}$`）。
2. **彻底去标识化并准备题库**：
   - 编辑 `rubric.yaml`（支持 `single_choice`、`multi_choice`、`likert`、`pairwise`、`ranking`、`text` 六类题型，原生支持 **`scope: per_arm` 逐方案多维度打分**、`group` 维度分组、可选 `assignment` 分组交叉派单与 HMAC 确定性双盲随机化）。
   - 编辑 `cases.jsonl`（**严禁包含任何患者姓名、住院号、就诊号、手机号、身份证号、精确检查时间戳或图像水印 PHI**；大尺寸影像/视频统一走对象存储 COS/S3 预签名直出 URL，严禁把大媒体代理压在网关宿主机上）。
3. **申请准入并配置变量与密钥**：向课题组私有管理主仓 `<org>/opl-ops-expert-eval` 提交 PR，在 `projects/registry.json` 登记项目（勾选 `"deidentified_confirmed": true`）。准入合并后，在本私有仓 `Settings -> Secrets and variables -> Actions` 配置：
   - **Repository Variable** `EVAL_ORIGIN`：评测平台根地址（例如 `https://eval.example.org`）；若仓库名不是 `eval-<slug>`，可额外设置 `EVAL_SLUG=<slug>`。
   - **Repository Secret** `EVAL_DEPLOY_TOKEN`：管理员下发的本项目专属部署同步密钥。
4. **推送自动同步 & 导入专家**：`git push origin main` 自动触发 `.github/workflows/sync.yml` 热更新线上题库；随后打开 `<EVAL_ORIGIN>/<slug>/admin/` 使用管理员口令登录（服务端签发 12h 随机 `admin_session` 并支持一键登出吊销），导入本地 `raters.csv`（可选 `assigned_cases` 列指定病例，**严禁将真实 `raters.csv` 提交入 Git**），一键生成每位医生的专属 Magic Link 与短口令。
5. **高效评审与论文级统计导出**：桌面宽屏自动启用「左病例 / 右粘性评分栏」，支持快捷键（`1–9` 打分、`Ctrl/⌘+Enter` 保存并下一例、`Alt+←/→` 翻例、`?` 查看帮助）。管理台内置实时汇总（各模型×各维度均值/中位数/IQR、Krippendorff’s α、过快/连点质控提醒与高分歧病例），并支持一键导出 `opl_eval_export.v1` JSONL、展平 `<qid>__<arm_id>` 揭盲 CSV 及 `/admin/report.json`（或离线运行 `opl-eval-analyze` 生成 Markdown 报告）。
