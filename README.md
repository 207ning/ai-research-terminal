# AI Research Terminal

个人 AI 投研终端，用于监控自选股、新闻、公告和市场异动，并通过大模型生成投研摘要、重要性评分和每日复盘。

## 第一版目标

- 使用 Python + Streamlit + SQLite 搭建本地 Web 投研终端
- 支持维护自选股列表
- 支持模拟新闻/公告数据
- 支持 AI 自动分析新闻影响
- 支持按重要性展示事件卡片
- 支持生成每日投研日报

## 技术栈

- Python
- Streamlit
- SQLite
- OpenAI API / Mock LLM
- AKShare / RSS / 公告数据源，后续接入

## 运行方式

```bash
pip install -r requirements.txt
streamlit run app.py
