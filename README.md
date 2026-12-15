# Análise de dados com Python e Pandas

Notebooks do curso de Ciência de Dados com Python da DIO, do básico da linguagem até a análise exploratória com gráficos.

## Conteúdo

| Notebook | Assunto |
|---|---|
| `Aula1_Introducao_Python.ipynb` | Fundamentos de Python |
| `aula2_Estrutura_de_dados.ipynb` | Listas, tuplas e dicionários (uma célula gera `TypeError` de propósito, para mostrar que tuplas são imutáveis) |
| `Aula3_Pandas.ipynb` | Primeiros passos com Pandas, usando a base Gapminder (CSV) |
| `Pandas_Aula4_e_5.ipynb` | Leitura e junção de planilhas Excel de vendas de cinco capitais do Nordeste, valores faltantes, novas colunas, agrupamentos e tratamento de datas |
| `Pandas_Aula6_Visualizacao.ipynb` | Gráficos com Matplotlib sobre as mesmas vendas |
| `Aula7_Analise_Exploratoria.ipynb` | Análise exploratória da base AdventureWorks: custos, lucro, prazos de envio e gráficos |

## Tecnologias

- Python 3
- Pandas
- Matplotlib
- Jupyter Notebook / Google Colab

## Como rodar

Os notebooks foram feitos no Google Colab. As bases de dados (Gapminder, planilhas das capitais e AdventureWorks) **não estão no repositório**: são as bases do curso, carregadas no Colab pelo upload de arquivos ou pelo Google Drive.

Para ver o código e os resultados, abra os notebooks aqui no GitHub. Para executar:

1. Abra o notebook no [Google Colab](https://colab.research.google.com/) (Arquivo → Abrir notebook → GitHub).
2. Envie a base de dados que o notebook lê (a aula 3 lê o CSV do Google Drive: monte o Drive ou ajuste o caminho) e execute as células.

Com versões recentes das bibliotecas, troque `error_bad_lines=False` por `on_bad_lines="skip"` (aula 3) e o estilo `seaborn` por `seaborn-v0_8` (aula 7).

## O que eu aprendi

- Ler dados de CSV e Excel com Pandas
- Limpar, juntar, agrupar e filtrar tabelas
- Trabalhar com datas
- Criar gráficos para explorar e comunicar dados
