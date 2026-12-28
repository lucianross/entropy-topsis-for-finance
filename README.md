# 熵权-TOPSIS 多维指标筛选与可视化工作台

本工作台是一个通用的多准则决策评价工具，支持多级指标体系配置、动态筛选入模、客观熵权与主客观组合赋权（AHP-博弈论）、共线性诊断（VIF）、三重敏感性与稳健性检验（蒙特卡洛模拟、单因素扰动、逐一剔除），以及横向对标与财务协同相关性分析。

## 🚀 本地运行
```bash
pip install -r requirements.txt
streamlit run app.py
```

## ☁️ 部署到 Streamlit Community Cloud

1. **在 GitHub 新建仓库**（如 `entropy-topsis-workbench`）。
2. **在项目根目录打开终端执行推送**：
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Entropy-TOPSIS Workbench"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```
3. **部署到 Streamlit Community Cloud**：
   - 打开 [https://share.streamlit.io/](https://share.streamlit.io/) 并用 GitHub 账号登录；
   - 点击 **New app**，选择对应仓库，Branch 填 `main`，Main file path 填 `app.py`；
   - 点击 **Deploy!**，等待约 1~2 分钟即可获得在线访问地址。
