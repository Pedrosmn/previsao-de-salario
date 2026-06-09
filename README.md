# Comparação de Modelos de Regressão para Predição Salarial

Projeto de análise e modelagem preditiva para estimar salários a partir de dados tabulares de funcionários.

O fluxo principal está no notebook [`main.ipynb`](main.ipynb), que lê a base [`p38a.xlsx`](p38a.xlsx), realiza pré-processamento, treina diferentes modelos de regressão e compara os resultados com validação cruzada.

## Base de dados

A planilha `p38a.xlsx` contém informações de funcionários com as seguintes colunas:

| Coluna | Descrição |
| --- | --- |
| `ID` | Identificador do registro |
| `EDUCAÇÃO` | Nível de escolaridade |
| `CARGO ` | Cargo do funcionário |
| `LOCAL` | Localidade |
| `IDADE` | Idade |
| `TEMPOCASA` | Tempo de casa |
| `SALARIO` | Salário, variável alvo do modelo |

## Objetivo

Comparar diferentes algoritmos de regressão para prever a variável `SALARIO` e identificar quais variáveis têm maior influência nas previsões.

## Etapas realizadas

1. Leitura da base de dados em Excel.
2. Remoção de outliers da variável `SALARIO` usando o intervalo interquartil.
3. Remoção da coluna `ID`.
4. Codificação das variáveis categóricas com `LabelEncoder`.
5. Separação entre variáveis explicativas (`X`) e variável alvo (`y`).
6. Treinamento e avaliação de modelos de regressão.
7. Comparação por validação cruzada com 5 folds.
8. Análise de importância das variáveis.
9. Geração de gráficos de apoio para interpretação dos resultados.

## Modelos avaliados

- Regressão Linear
- Árvore de Decisão
- Random Forest
- KNN
- SVM
- Rede Neural

## Métricas

Os modelos são avaliados com:

- `R² médio`
- `R² std`
- `MAE médio`
- `RMSE médio`

No resultado salvo no notebook, a Regressão Linear apresentou o melhor desempenho médio entre os modelos testados.

## Dependências

Para executar o notebook, instale as bibliotecas abaixo:

```bash
pip install pandas numpy scikit-learn matplotlib openpyxl jupyter
```