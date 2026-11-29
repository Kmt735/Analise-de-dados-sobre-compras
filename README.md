# Estatística aplicada a um e-commerce

**Pergunta:** Sessões que terminam em compra passam, em média, mais tempo nas páginas de produtos?

[Abrir a apresentação de 9 slides](https://chatgpt.com/space/page_6e32332d3ad481919447fc8c0d6ce263).

## Como reproduzir a análise

Abra um terminal na pasta extraída do ZIP. A execução foi verificada com Python 3.12. No Windows, use os comandos abaixo no PowerShell. Se precisar, troque `py -3.12` por `python`.

```powershell
py -3.12 -m pip install -r requirements.txt
py -3.12 analise.py
```

Em Linux ou macOS, use:

```bash
python3 -m pip install -r requirements.txt
python3 analise.py
```

A instalação inicial precisa de internet para as bibliotecas. Depois que elas estiverem instaladas, o script roda offline. O CSV original já está em `dados/`. Cada execução regrava os arquivos da pasta `resultados/` com a mesma amostra, desde que sejam mantidos o CSV, a ordem das linhas e as versões das bibliotecas.

| Arquivo | Conteúdo |
|---|---|
| `analise.py` | Leitura do CSV, sorteio, estatística descritiva, teste t, conferência da fórmula e boxplot |
| `resultados/amostra.csv` | 200 sessões sorteadas, com o número da linha no CSV original |
| `resultados/resumo.csv` | Tamanho, média, mediana, desvio-padrão, mínimo e máximo por grupo |
| `resultados/teste.json` | Diferença, erro padrão, estatística t, graus de liberdade e valor-p |
| `resultados/boxplot.png` | Distribuição dos tempos por grupo |
| `Relatorio_Estatistica_Ecommerce.docx` | Relatório editável do trabalho |
| `Roteiro_Apresentacao.md` | Sequência sugerida para a fala e a demonstração |

O terminal deve mostrar diferença média de **634,54 s**, estatística **t = 2,3991** e valor-p unilateral de **0,00868520**.

## Origem dos dados

O arquivo `dados/online_shoppers_intention.csv` foi obtido da UCI e acompanha este trabalho sem alterações. SAKAR, C.; KASTRO, Y. *Online Shoppers Purchasing Intention Dataset*. UCI Machine Learning Repository, 2018. DOI [10.24432/C5F88Q](https://doi.org/10.24432/C5F88Q). Licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
