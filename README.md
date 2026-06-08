# Heterogeneidade Regional das Emissões de GEE e Desenvolvimento Municipal no Brasil

> **Lucas Gabriel de Paiva Souza** — Universidade Federal de Minas Gerais (UFMG), 2026

---

## Pergunta de Pesquisa

É possível identificar grupos de municípios brasileiros com perfis distintos de desenvolvimento socioeconômico, estrutura produtiva e composição das emissões de gases de efeito estufa?

## Objetivo

Identificar e caracterizar tipologias de municípios brasileiros a partir da combinação entre nível de desenvolvimento socioeconômico, estrutura produtiva e composição das emissões de GEE, utilizando técnicas de análise multivariada.

---

## Contexto

A literatura sobre economia ambiental sugere que o crescimento econômico está associado à estrutura produtiva, o que afeta as emissões de gases de efeito estufa (Grossman & Krueger, 1995). Como o Brasil apresenta forte heterogeneidade regional em sua estrutura de produção (agropecuária, industrial e de serviços), pressupõe-se que diferentes estruturas produtivas estão associadas a diferentes perfis de emissão.

A análise é realizada em nível municipal, cobrindo todos os municípios do Brasil, com dados referentes ao ano de **2010** — escolhido pela compatibilidade entre as bases SEEG e Atlas do Desenvolvimento Humano.

---

## Estrutura do Notebook

| Seção | Conteúdo |
|---|---|
| **1. Configuração** | Instalação de dependências e importação de bibliotecas |
| **2. Coleta de Dados** | Leitura das bases SEEG + Atlas, shapefile IBGE e validação do merge |
| **3. Pré-processamento** | Tratamento de NAs, imputação pela mediana, padronização e limpeza de shares |
| **4. PCA** | Ajuste do modelo, variância explicada, loadings e interpretação dos componentes |
| **5. Clustering** | Dendrograma, comparação de soluções (k = 4, 5, 6), métricas de qualidade e mapas |
| **6. Discussão** | Justificativa metodológica da estratégia PCA + Clustering Hierárquico |

---

## Dados

### SEEG — Sistema de Estimativas de Emissões de GEE
Emissões em CO₂ equivalente (CO₂e GWP-AR5), desagregadas por município e setor:

- Agropecuária
- Energia
- Processos industriais
- Resíduos
- Mudança no uso da terra

### Atlas do Desenvolvimento Humano (PNUD/IPEA/FJP)
Indicadores sociais com base no Censo 2010:

- Esperança de vida ao nascer
- % da população em domicílios urbanos com coleta de lixo
- % da população em domicílios com abastecimento de água e esgotamento sanitário inadequados
- Taxa de analfabetismo — 18 anos ou mais
- Taxa de desocupação — 18 anos ou mais
- Renda per capita
- População urbana

---

## Metodologia

O estudo combina duas técnicas multivariadas:

1. **Análise de Componentes Principais (PCA):** reduz a dimensionalidade das variáveis, facilitando a visualização e eliminando multicolinearidade antes do clustering.

2. **Clustering Hierárquico:** agrupa municípios com perfis semelhantes a partir dos escores PCA. Foram testadas soluções com k = 4, 5 e 6 clusters, avaliadas por métricas de qualidade (Silhouette, Davies-Bouldin).

### Componentes Principais Identificados

| Componente | Nome | Variância Explicada | Interpretação |
|---|---|---|---|
| **PC1** | Eixo Socioeconômico | ~30% | Gradiente de desenvolvimento humano: renda, expectativa de vida e saneamento vs. analfabetismo e pressão fundiária |
| **PC2** | Eixo de Complexidade Emissora | ~21% | Transição da base produtiva: setores urbano-industriais (energia + resíduos) vs. agropecuária |
| **PC3** | Eixo Fundiário-Ambiental | ~14% | Tensão entre desmatamento ativo e agropecuária consolidada |

---

## Tecnologias

- **Python 3.12**
- `pandas`, `numpy` — manipulação de dados
- `geopandas` — dados geoespaciais
- `scikit-learn` — PCA e métricas de clustering
- `scipy` — clustering hierárquico
- `matplotlib`, `seaborn` — visualização

---

## Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/nome-do-repositorio.git
   cd nome-do-repositorio
   ```

2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

3. Baixe o shapefile municipal e coloque na raiz do projeto:
   - **`BR_Municipios_2025.gpkg`** — [Download via Google Drive](https://drive.google.com/file/d/1jJkkwQOsVgmDx0uT5PS5Rlvp9JNz9mgW/view?usp=sharing)
   - `base_final.csv` — base tabular SEEG + Atlas (já inclusa no repositório)

4. Abra o notebook:
   ```bash
   jupyter notebook Trabalhomaru_portfolio.ipynb
   ```

---

## Referências

EVERITT, Brian et al. *Cluster analysis*. 5. ed. Chichester: John Wiley & Sons, 2011.

GROSSMAN, Gene M.; KRUEGER, Alan B. Economic growth and the environment. *The Quarterly Journal of Economics*, v. 110, n. 2, p. 353–377, 1995.

KAUFMAN, Leonard; ROUSSEEUW, Peter J. *Finding groups in data: an introduction to cluster analysis*. New York: Wiley, 1990.

PROGRAMA DAS NAÇÕES UNIDAS PARA O DESENVOLVIMENTO (PNUD); INSTITUTO DE PESQUISA ECONÔMICA APLICADA (IPEA); FUNDAÇÃO JOÃO PINHEIRO (FJP). *Atlas do desenvolvimento humano no Brasil*. Brasília: PNUD, IPEA, FJP, 2013. Disponível em: http://www.atlasbrasil.org.br.

SISTEMA DE ESTIMATIVAS DE EMISSÕES E REMOÇÕES DE GASES DE EFEITO ESTUFA (SEEG). *Base de dados de emissões de gases de efeito estufa no Brasil*. Observatório do Clima, 2023. Disponível em: https://seeg.eco.br.
