<div align="center">

# 🌡️ Vatavaran

### Temperature Prediction & Control System

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=FF6B35&center=true&vCenter=true&width=700&lines=LSTM-powered+temperature+forecasting.;Understands+%22it's+too+hot%22+in+plain+English.;1.5M%2B+sensor+readings+over+384+days." alt="Typing SVG" />

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-3DA639?logo=opensourceinitiative&logoColor=white" />
</p>

<em>Combines LSTM deep learning, natural-language command parsing, and intuitive GUIs to forecast and control indoor temperature.</em>

</div>

---

## ✨ What it does

1. **🔮 Predict future temperatures** — LSTM deep learning forecasts temperature with sub-degree precision
2. **🗣️ Parse natural-language commands** — understands "it's too hot" or "set temperature to 22 degrees"
3. **📊 Analyze temperature patterns** — discovers daily and seasonal patterns from sensor data
4. **📈 Visualize data** — generates plots and analysis reports
5. **🎛️ Control settings** — GUI interfaces for temperature adjustment and monitoring

## 📐 Project stats

| Metric | Value |
|---|---|
| Dataset size | 1.5M+ sensor readings |
| Time span | 384 days |
| Temporal resolution | 15-minute intervals |
| Engineered features | 90 time-series features |
| Supported NL commands | 50+ variations |

> Model accuracy figures (training ~99%, MAE ~±0.35 °C) are reported from the author's own runs on
> this dataset and will vary with retraining and split.

![Daily temperature patterns](15min_pattern_analysis/15min_daily_temperature_patterns.png)

## 🚀 Quick start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Launch a GUI
python gui/temperature_prediction_gui.py      # forecasting
python gui/nlp_command_parser_gui.py          # natural-language control

# 3. Or try the NLP parser from the CLI
python nlp/cli_demo.py
```

## 🧠 How it's built

| Component | What's inside |
|---|---|
| **ML model** | LSTM neural network for time-series temperature forecasting (TensorFlow) |
| **NLP engine** | Lexicon + rule-based command parser (`nlp/command_parser.py`, `nlp/lexicons.py`) with a JSONL test set |
| **GUIs** | Tkinter / Streamlit front ends for prediction and control (`gui/`) |
| **Data pipeline** | Quality checks, gap detection, and 15-minute aggregation (`codes/`, `15min_pattern_analysis/`) |

## 📁 Project layout

```
gui/                       Tkinter / Streamlit interfaces
nlp/                       natural-language command parser + lexicons + tests
codes/                     data-quality and combination scripts
15min_pattern_analysis/    pattern discovery, plots, and reports
masterplan/                orchestration / logging
requirements.txt
```

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)

---

<div align="center">
<sub>Built by <a href="https://github.com/hirakparekh">@hirakparekh</a> · Licensed under MIT</sub>
</div>
