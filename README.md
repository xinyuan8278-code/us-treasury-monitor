# 美债 5Y / 10Y / 20Y 收益率监控

固收投资经理用的美债收益率监控页，数据源为美国财政部官方 CMT（Daily Treasury Par Yield Curve Rates）。

- **线上地址**：https://xinyuan8278-code.github.io/us-treasury-monitor/
- **更新计划**：每周一、周三、周五 09:30（北京时间）各一次，由 `.github/workflows/scheduled-update.yml` 定时执行
- **数据源**：U.S. Department of the Treasury — Daily Treasury Par Yield Curve Rates（官方 CSV 视图，未改动）
- **部署方式**：GitHub Pages（main 分支根目录，push 后自动发布，无需额外配置或密钥）

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 监控页（纯静态） |
| `data.js` | 数据层 `window.TREASURY_DATA`，由抓取脚本生成，勿手改 |
| `vendor/chart.umd.min.js` | 图表库（本地引用） |
| `fetch_us_treasury.py` | 抓官方 CSV 生成 `data.js` |
| `.github/workflows/scheduled-update.yml` | 定时任务：一/三/五 09:30 抓数 → 提交 `data.js` → Pages 自动发布 |

## 手动跑一次

```bash
python fetch_us_treasury.py      # 更新本地 data.js
git add data.js && git commit -m "data: 手动刷新" && git push   # Pages 自动生效
```

---

本页仅供内部研究参考，不构成投资建议。
