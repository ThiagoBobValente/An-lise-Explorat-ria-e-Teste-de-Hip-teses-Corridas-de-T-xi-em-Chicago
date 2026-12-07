# 🚕 Análise Exploratória e Teste de Hipóteses: Corridas de Táxi em Chicago

Este projeto tem como objetivo analisar padrões de corridas de táxi na cidade de Chicago (Zuber), identificando as principais empresas atuantes, os bairros mais procurados como destino e avaliando o impacto das condições climáticas na duração das viagens para o Aeroporto Internacional O'Hare.

---

## 📋 Índice
- [Sobre o Projeto](#-sobre-o-projeto)
- [Conjuntos de Dados](#-conjuntos-de-dados)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Principais Insights](#-principais-insights)
- [Teste de Hipóteses](#-teste-de-hipóteses)
- [Como Executar](#-como-executar)

---

## 🎯 Sobre o Projeto

A análise foi dividida em duas etapas principais:
1. **Análise Exploratória de Dados (EDA):** Identificação das 10 principais empresas de táxi em volume de corridas e dos 10 principais bairros de destino com base na média de viagens.
2. **Teste de Hipóteses Estatísticas:** Verificação se a duração média das corridas que saem do bairro **Loop** em direção ao **Aeroporto Internacional O'Hare** sofre alteração significativa em sábados chuvosos.

---

## 📊 Conjuntos de Dados

Os dados utilizados foram extraídos previamente via consultas SQL e divididos em três arquivos CSV:

* `project_sql_result_01.csv`: Contém o nome das empresas de táxi (`company_name`) e o número total de corridas realizadas por cada uma (`trips_amount`).
* `project_sql_result_04.csv`: Contém os bairros de destino de Chicago (`dropoff_location_name`) e a média de corridas finalizadas em cada local (`average_trips`).
* `project_sql_result_07.csv`: Contém dados de viagens realizadas aos sábados do Loop até o Aeroporto O'Hare, incluindo data/hora de início (`start_ts`), condições climáticas (`weather_conditions` — *Good* ou *Bad*) e duração da viagem em segundos (`duration_seconds`).

---

## 🛠️ Tecnologias Utilizadas

* **Python 3.9+**
* **Pandas** (manipulação e análise de dados)
* **NumPy** (operações numéricas)
* **Matplotlib & Seaborn** (visualização de dados)
* **SciPy** (testes estatísticos)
* **Jupyter Notebook**

---

## 💡 Principais Insights

### 1. Domínio de Mercado (Empresas de Táxi)
* A **Flash Cab** lidera o mercado com ampla vantagem, registrando **19.558 corridas** no período analisado.
* Em seguida aparecem **Taxi Affiliation Services** (11.422 corridas) e **Medallion Leasing** (10.367 corridas), com as demais companhias mantendo volumes bastante próximos entre si.

### 2. Bairros Mais Procurados (Destinos)
* O centro financeiro **Loop** é o principal destino das corridas, com uma média de **10.727,47 viagens**.
* **River North** ocupa a segunda posição (**9.523,67 viagens**), seguido por **Streeterville** (**6.664,67**) e **West Loop** (**5.163,67**).

---

## 🧪 Teste de Hipóteses

Para avaliar o impacto do clima na duração das viagens entre o **Loop** e o **Aeroporto O'Hare** aos sábados, aplicou-se um **Teste t de Student para amostras independentes** com nível de significância $\alpha = 0.05$:

* **$H_0$ (Hipótese Nula):** A duração média das corridas **não muda** nos sábados chuvosos.
* **$H_1$ (Hipótese Alternativa):** A duração média das corridas **muda** nos sábados chuvosos.

### Resultados Obtidos:
* **Sábados com clima bom (*Good* - 888 corridas):** Média de $1999.68\text{ s}$ ($\approx 33,3\text{ min}$) | Desvio padrão: $759.20\text{ s}$
* **Sábados chuvosos (*Bad* - 180 corridas):** Média de $2427.21\text{ s}$ ($\approx 40,5\text{ min}$) | Desvio padrão: $721.31\text{ s}$
* **Estatística $t$:** $6.9462$
* **p-value:** $< 0.0001$

**Conclusão:** Como $p < 0.05$, rejeitamos a hipótese nula ($H_0$). Há forte evidência estatística de que as condições climáticas adversas aumentam significativamente o tempo médio de deslocamento até o aeroporto aos sábados.

---

## 🚀 Como Executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   ```
2. Instale as dependências necessárias:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```
3. Certifique-se de que os arquivos `.csv` estejam no diretório `/datasets/` (ou ajuste o caminho no código) e execute o notebook:
   ```bash
   jupyter notebook
   ```
