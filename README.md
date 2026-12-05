# Projeto ML Hype — Predição de Óbito em Pacientes com Insuficiência Cardíaca

## Sobre o projeto

Este projeto tem como objetivo analisar dados clínicos de pacientes com insuficiência cardíaca e construir um modelo de classificação capaz de prever o risco de óbito, a partir de variáveis clínicas coletadas durante o período de acompanhamento.

## Dataset

O dataset utilizado é o **Heart Failure Clinical Records**, contendo registros clínicos de pacientes, com as seguintes variáveis:

| Coluna | Descrição |
|---|---|
| `age` | Idade do paciente |
| `creatinine_phosphokinase` | Nível da enzima CPK no sangue (mcg/L) |
| `ejection_fraction` | Percentual de sangue que sai do coração a cada contração |
| `platelets` | Plaquetas no sangue (kiloplatelets/mL) |
| `serum_creatinine` | Nível de creatinina sérica (mg/dL) |
| `serum_sodium` | Nível de sódio sérico (mEq/L) |
| `time` | Período de acompanhamento (dias) |
| `DEATH_EVENT` | Variável alvo — óbito (1) ou não (0) durante o acompanhamento |

> Fonte: https://www.kaggle.com/datasets/andrewmvd/heart-failure-clinical-data

## Análise Exploratória e Tratamento de Outliers

Foi realizada uma análise de outliers em todas as variáveis numéricas utilizando o método do **Intervalo Interquartil (IQR)**, com visualização via boxplots.

**Decisão:** os outliers **não foram removidos**. Essa decisão foi tomada com base na análise de importância de variáveis da árvore de decisão treinada posteriormente:

- Apenas `serum_creatinine` e `ejection_fraction` se mostraram relevantes para o modelo.
- Em `serum_creatinine`, valores acima de 1.8 mg/dL estão diretamente associados a maior risco de óbito — ou seja, os "outliers" carregam sinal preditivo real e não podem ser tratados como ruído.
- Em `ejection_fraction`, embora existam outliers, eles têm baixo impacto na decisão do modelo.
- As demais variáveis com outliers (`creatinine_phosphokinase`, `platelets`) não foram selecionadas como relevantes pela árvore, portanto seus outliers não afetam a predição final.

## Modelagem

- **Modelo utilizado:** Árvore de Decisão (Decision Tree Classifier)
- **Variáveis mais relevantes:** `serum_creatinine`, `ejection_fraction`
- **Resultados:** 

| Métrica | Valor |
|---|---|
| Recall | 0.47368421052631576|
| Precision |0.5625| 
| f1 | 0.5142857142857142 |

## Tecnologias utilizadas

- Python 3.11
- pandas
- seaborn / matplotlib
- scikit-learn

## Estrutura do repositório

```
projeto-ml-hype/
├── README.md
├── requirements.txt
├── notebook/
   └── data/
     └── heart_failure_clinical_records.csv
   └── images/
     └── decision_tree_classifier.png
     └── feature_boxplot.png 
     └── feature_importance.png
   └── main.ipynb
```

## Como executar

```bash
git clone https://github.com/KGBS3/projeto_machine_learning_heart_failure_prediction.git
cd projeto-ml-hype
pip install -r requirements.txt
jupyter notebook notebook/main.ipynb
```

## Principais conclusões

- Pela pouca quantidade de dados no dataset não é possível afirmar com certeza que o modelo funcionará com perfeição em casos mais complexos
- Mesmo com essas limitações ainda foi possível verificar, utilizando cross-validation, que o modelo traz bons resultados.

## Autor

Kauane Bernardo 