
# Data Analytics — Visuais com Viés Estatístico (Projeto Fictício)

[![status](https://img.shields.io/badge/status-fict%C3%ADcio-blue)]() [![license](https://img.shields.io/badge/license-MIT-green.svg)]() [![made-with](https://img.shields.io/badge/made_with-Python_3.10+-yellow)]()

Repositório **fictício** que implementa um fluxo de **Data Analytics** com **visuais baseados em análises estatísticas** (intervalos de confiança, efeito, bootstrap e anotações interpretáveis), seguindo um **passo a passo** inspirado na aba *“entendendo o desafio”* e nas **modificações apontadas pela expert** (documentadas em `/docs/modificacoes-da-expert.md`).

## 🔭 Objetivo
- Produzir **visuais orientados por evidência estatística** (não apenas decorativos)
- Destacar **diferenças com incerteza** (IC 95%), **efeitos** e **tendências**
- Entregar um **pipeline reprodutível** e leve (pandas + numpy + matplotlib)

## 📦 Conteúdo
- **Dados sintéticos** em `data/synthetic_transactions.csv`
- **Scripts** em `src/` que geram **figuras e relatório** em `reports/`
- **Documentação** com passo a passo e diretrizes em `docs/`
- **Checklist de qualidade estatística** em `test/stats-quality-checklist.md`

## 🚀 Como Rodar
Sem dependências além de **Python 3.10+**, **pandas**, **numpy** e **matplotlib** (todas padrão em ambientes de ciência de dados).

```bash
# 1) (opcional) criar venv
python3 -m venv .venv && source .venv/bin/activate
pip install pandas numpy matplotlib

# 2) Executar o pipeline
python src/run_all.py

# 3) Ver resultados
#   - relatórios e figuras em ./reports/
```

## 🧭 Passo a Passo
1. **Ingestão e limpeza** do dataset
2. **EDA estatístico** (distribuições, assimetria, outliers)
3. **Comparação entre grupos (A/B)** via **bootstrap** do efeito
4. **Séries temporais** com **bandas de confiança**
5. **Visuais anotados** (insights e interpretações no gráfico)
6. **Relatório consolidado** com métricas-chave

## 📁 Estrutura
```
data-analytics-stat-viz-repo/
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── SECURITY.md
├── .editorconfig
├── .gitignore
├── data/
│   └── synthetic_transactions.csv
├── docs/
│   ├── entendendo-o-desafio.md
│   ├── modificacoes-da-expert.md
│   └── guia-interpretacao-de-graficos.md
├── reports/
│   ├── insight_report.md
│   └── figures/
│       ├── histogram_spend.png
│       ├── box_violin_spend_by_cohort.png
│       ├── uplift_bar_cohort_mean_spend.png
│       └── timeseries_mean_spend_ci.png
├── src/
│   ├── run_all.py
│   ├── preprocess.py
│   └── analysis.py
├── test/
│   └── stats-quality-checklist.md
└── .github/
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/
        ├── bug_report.md
        └── feature_request.md
```

## 🧪 Qualidade & Estatística
- Intervalos de confiança (95%) via **bootstrap**
- Medidas robustas (média **e** mediana) 
- **Tamanho de efeito** (Cohen's d) e diferenças absolutas/relativas
- Séries temporais com **bandas de incerteza**

## 🤝 Contribuindo
Veja `CONTRIBUTING.md` e utilize os templates em `.github/`.

## 📜 Licença
MIT (`LICENSE`).

—
*Criado em 2026-03-09 para fins educacionais.*
