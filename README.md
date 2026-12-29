<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2e1608,50:5a2e15,100:9a5b2c&height=180&section=header&text=Soil%20That%20Speaks&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=From%20folk%20sayings%20to%20farm%20drones%20that%20act&descAlignY=58" alt="Soil That Speaks" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![Kaggle](https://img.shields.io/badge/Kaggle-FFCB2F?style=for-the-badge&logo=kaggle&logoColor=white)

**[🚀 Live website](https://nirban-roy.github.io/SLM-Guided-Drone/)**

</div>

Old farming sayings are used to tune small language models, so that a low cost farm drone can decide when to spray and when to wait.

## ✨ Features

| | |
|---|---|
| 📜 **Traditional knowledge** | 4,089 sayings in 14 Indian languages, with meanings and verdicts |
| 🧠 **Small models** | 11 language models of 0.13 to 3.8 billion parameters, tuned with LoRA |
| ✅ **Chain of checks** | Narrow yes or no questions, asked in both orders |
| ⚖️ **Fair test** | Base and tuned, direct and checked, with significance tests |
| 🌱 **Sensor nodes** | Moisture, temperature, pH and NPK probes on an ESP32 |
| 🚁 **Spray gate** | Fixed rules decide; the model never writes a flight command |

## 🔄 How it works

```mermaid
flowchart LR
    S[("Folk<br/>sayings")]:::store --> T["Tune<br/>small models"]:::process
    Q[("Farmer<br/>questions")]:::store --> E["Test base<br/>and tuned"]:::process
    T --> E --> M["Smallest good<br/>model"]:::data
    N(["Sensor<br/>node"]):::input --> R[/"Soil<br/>readings"/]:::data
    R --> A{"Out of<br/>range?"}:::decision
    A -- "Yes" --> C{"Any reason<br/>to wait?"}:::decision
    M -.-> C
    C -- "Yes" --> W(["Wait"]):::safe
    C -- "No" --> P(["Spray"]):::output
    classDef input fill:#0b2e1d,stroke:#04140c,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#14532d,stroke:#0b2e1d,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#2f855a,stroke:#14532d,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef decision fill:#d9730d,stroke:#7c3f04,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef safe fill:#4a5568,stroke:#1a202c,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef store fill:#6b4c9a,stroke:#3a2760,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#c53030,stroke:#63171b,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

You need a web browser and a free [Kaggle](https://www.kaggle.com) account, which gives you a GPU.

**Get only the `code` and `data` folders.** Use the download button on the [live website](https://nirban-roy.github.io/SLM-Guided-Drone/#code), or run:

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/Nirban-Roy/SLM-Guided-Drone.git
cd SLM-Guided-Drone
git sparse-checkout set code data
```

### Tune and test the models

<img src="figures/run-training.svg" alt="Steps to tune and test the models" width="640">

### Farmer questions test

<img src="figures/run-farmer.svg" alt="Steps to run the farmer questions test" width="640">

The tuned adapters are not stored here because of their size. Your own run creates them, and results of a new run can differ slightly. This is research code, not farming advice.

## 🗂️ Directory structure

```text
SLM-Guided-Drone/
├── code/
│   ├── 1_model_training_and_selection.ipynb
│   └── 2_farmer_questions_test.ipynb
├── data/
│   ├── farmer_questions.jsonl
│   ├── questions.jsonl
│   └── train.jsonl
├── figures/
├── results/
│   ├── farmer-test/
│   └── sayings-test/
├── README.md
└── index.html
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
