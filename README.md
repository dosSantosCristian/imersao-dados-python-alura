# Imersão Dados Python - Alura 🚀

Repositório destinado ao projeto desenvolvido durante a **Imersão Dados Python** da Alura. O foco principal foi a análise exploratória de dados e a criação de um dashboard interativo utilizando Python.

## 📌 Sobre o Projeto
O projeto consiste em uma análise detalhada sobre o mercado de trabalho em Ciência de Dados, explorando variáveis como salários, níveis de experiência, modelos de trabalho (remoto/presencial) e tecnologias mais utilizadas. 

Os dados foram processados com **Pandas**, visualizados com **Plotly/Seaborn** e transformados em uma aplicação web funcional através do **Streamlit**.

## 🛠️ Tecnologias Utilizadas
* **Python 3.x**
* **Pandas**: Manipulação e tratamento de dados.
* **Plotly / Seaborn / Matplotlib**: Visualizações gráficas.
* **Streamlit**: Criação do dashboard interativo.
* **Google Colab**: Ambiente de desenvolvimento inicial e testes.

## 📊 Funcionalidades
- [x] Limpeza e tratamento de dados corrompidos ou ausentes.
- [x] Análise de salários por nível de senioridade (Junior, Mid, Senior, Specialist).
- [x] Comparação salarial entre diferentes países e moedas.
- [x] Filtros interativos para exploração personalizada dos dados no dashboard.

## 📁 Estrutura do Repositório
* `notebooks/`: Arquivos `.ipynb` com a análise exploratória passo a passo.
* `data/`: Conjunto de dados utilizado (CSV).
* `app.py`: Código fonte da aplicação Streamlit.
* `requirements.txt`: Lista de dependências para rodar o projeto.

## 🚀 Como executar o projeto localmente

1. Clone o repositório:
   ```bash
   git clone [https://github.com/dosSantosCristian/imersao-dados-python-alura.git](https://github.com/dosSantosCristian/imersao-dados-python-alura.git)
   
2. Acesse a pasta do projeto:
  ```bash
cd imersao-dados-python-alura

3. Instale as dependências:
  ```bash
pip install -r requirements.txt

4. Execute o dashboard:
  ```bash
streamlit run app.py
