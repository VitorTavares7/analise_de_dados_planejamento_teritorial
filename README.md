# 🗺️ Análise de Dados de Planejamento Territorial

Este projeto explora dados de mobilidade urbana e socioeconômicos da Região Metropolitana de São Paulo (RMSP), com foco na relação entre renda e padrões de deslocamento.

## 📊 Fonte dos Dados

Os dados são provenientes da **Pesquisa Origem e Destino (OD) do Metrô de São Paulo** [1], um levantamento abrangente sobre mobilidade urbana. Os arquivos CSV utilizados são:

- `dados_viagens.csv`
- `dados_mais_pobres.csv`
- `dados_mais_ricos.csv`
- `dados_faixa_de_renda.csv`

Estes arquivos estão localizados na pasta `dados/`.

## 🛠️ Etapas da Análise

1.  **Preparação dos Dados**: Importação e tratamento dos arquivos CSV com `pandas`.
2.  **Análise Exploratória**: Investigação da proporção de viagens por modal e distribuição de renda.
3.  **Análise de Correlação**: Identificação de relações entre variáveis socioeconômicas e faixas de renda (alta e baixa).
4.  **Visualização de Dados**: Geração de gráficos de dispersão (`pairplot` do `seaborn`) para ilustrar as correlações, salvos na pasta `graficos/`.

## 📈 Principais Resultados

-   **Modais de Transporte**: `A pé` é o modal mais utilizado, seguido por `Dirigindo automóvel` e `Ônibus`.
-   **Zonas de Alta Renda**: Correlação positiva com `Superior Completo`, `Profissional Liberal` e `Dono de Negócio Familiar`.
-   **Zonas de Baixa Renda**: Correlação positiva com `Não Alfabetizado/Fundamental I Incompleto`, `Sem Trabalho`, `Aposentado` e `Estudante`.

## 📁 Estrutura do Repositório

```
.
├── analise_de_dados_planejamento_territorial.ipynb
├── README.md
├── dados/
│   ├── dados_viagens.csv
│   ├── dados_mais_pobres.csv
│   ├── dados_mais_ricos.csv
│   └── dados_faixa_de_renda.csv
└── graficos/
    ├── grafico_relacao_mais_ricos.png
    └── grafico_relacao_mais_pobres.png
```

## 📝 Conclusão

Esta análise demonstra a complexa relação entre mobilidade urbana e fatores socioeconômicos, fornecendo insights valiosos para o planejamento territorial e políticas de transporte.

### Referências

[1] Metrô de São Paulo. *Pesquisa Origem e Destino*. Disponível em: [https://www.metro.sp.gov.br/pt_BR/pesquisa-od/](https://www.metro.sp.gov.br/pt_BR/pesquisa-od/)

---
Desenvolvido por **Manus AI**

