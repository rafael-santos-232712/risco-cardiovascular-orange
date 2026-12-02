# ❤️ Risco Cardiovascular com Orange Data Mining (70 mil pacientes)

Projeto de **aprendizado supervisionado sem código** feito no [Orange Data Mining](https://orangedatamining.com/), seguindo o ciclo **CRISP-DM**: da limpeza de 70.000 fichas de consulta até um modelo salvo e avaliado em dados nunca vistos.

## 🎯 Objetivo

Prever se uma pessoa tem **doença cardiovascular** (sim/não) a partir de idade, medidas corporais, pressão arterial, colesterol, glicose e hábitos de vida.

## 📊 Dados

- `dados/doenca_cardiovascular_70mil.csv` — 70.000 registros, 12 variáveis + alvo, **versão em português** de uma base pública no formato do *Cardiovascular Disease dataset* (Kaggle). Confira a fonte e os termos de uso antes de redistribuir.
- Alvo balanceado (~50% sim / ~50% não).

## 🔬 Metodologia (workflow `projeto-doenca-cardiovascular25.ows`)

1. Carregar o CSV
2. Limpar valores impossíveis (ex.: pressão "máxima" de 16.020 e pressão negativa) → **68.528 pacientes** na base tratada
3. Análise gráfica
4. Separar **70% treino / 15% validação / 15% teste**
5. Treinar 5 métodos (Árvore, Regressão Logística, Naive Bayes, kNN, Random Forest)
6. Comparar na validação e escolher o melhor
7. Teste final e **salvar o modelo**

![Workflow no Orange](imagens/visao-geral-workflow.png)

## 📈 Resultados

Validação: Random Forest 73,4% (melhor), Árvore 73,1%, Regressão Logística 73,0%, Naive Bayes 73,0%, kNN 71,5%.

**Teste final (10.279 pacientes novos), Random Forest (100 árvores, profundidade máx. 10):**

| Acurácia | AUC | Sensibilidade | Especificidade | Precisão |
|:---:|:---:|:---:|:---:|:---:|
| 73,0% | 0,792 | 66,8% | 79,0% | 75,7% |

**Achados:** pressão sistólica ≥ 140 → 84% com doença; 55+ anos com colesterol acima do normal → 63%; < 55 anos com pressão e colesterol normais → 25%. Sexo, fumo e álcool quase não alteraram o resultado nesta base.

## ⚠️ Limitações

A base não tem exames como eletrocardiograma, e fumo/álcool são autodeclarados. Exercício acadêmico de triagem — **não substitui avaliação médica**.

## 🗂️ Estrutura

```
├── projeto-doenca-cardiovascular25.ows   # workflow do Orange
├── dados/      # CSV original + treino/validação/teste (.tab)
├── modelos/    # modelo salvo (.pkcls)
├── imagens/    # visão geral do workflow
└── docs/       # apresentação (PPTX)
```

## ▶️ Como abrir

1. Instale o Orange 3 (versão 3.40+).
2. Abra o `.ows` **mantendo `dados/` e `modelos/` ao lado dele** (caminhos relativos).
3. O workflow leva ~1 minuto para processar as 70 mil linhas.

## 🛠️ Tecnologias

Orange Data Mining · CRISP-DM · Random Forest

## 👥 Autoria

Trabalho em grupo — Disciplina de Aprendizagem Supervisionada. Integrantes: **Rafael Rodrigues**, **Patricia Lima**, **Carlos**.
