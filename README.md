# 闲鱼选品

`闲鱼选品` 是一个 Codex / Claude skill，用于测试和修复闲鱼选品、二手租赁、投资回报率 ROI 网站。

它适合处理这类项目：

- React/Vite 前端 + Node/Express 后端
- SQLite / `better-sqlite3` 数据库
- 产品市场数据需要手动刷新或定期刷新
- 有投资预算、持有年限、IRR/ROI、现金流图表等计算
- 使用 Recharts，看板可能在 Tabs 里出现 0 高度空白图表
- 当前文件夹可能只是空壳，需要先找到真实源码

## 使用方式

把这个仓库放到你的本地 skills 目录，目录名保持为 `闲鱼选品`，然后在 Codex / Claude 中直接说：

```text
用闲鱼选品帮我测试网站有没有 bug，并修复
```

## 探针脚本

本仓库自带一个只读探针脚本，不会修改项目文件：

```bash
python3 scripts/qa_probe.py --root /path/to/app
```

如果本地服务已经启动，也可以检查接口：

```bash
python3 scripts/qa_probe.py \
  --root /path/to/app \
  --backend-url http://127.0.0.1:3001 \
  --frontend-url http://127.0.0.1:5174
```

需要测试刷新接口时：

```bash
python3 scripts/qa_probe.py --root /path/to/app --backend-url http://127.0.0.1:3001 --post-refresh
```

## 文件结构

```text
闲鱼选品/
├─ SKILL.md
├─ agents/
│  └─ openai.yaml
├─ scripts/
│  └─ qa_probe.py
└─ README.md
```
