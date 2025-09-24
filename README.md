# DarwinML

Projeto de aprendizado de máquina que aplica algoritmos evolutivos inspirados na teoria de Darwin para otimizar modelos de classificação e regressão.

## 🚀 Objetivo

Demonstrar como algoritmos genéticos podem ser usados para otimizar hiperparâmetros de modelos de machine learning, comparando com métodos tradicionais como GridSearchCV.

## 🧠 Tecnologias Utilizadas

- Python
- scikit-learn
- DEAP (algoritmos genéticos)
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook

## 📁 Estrutura do Projeto

```bash
DarwinML/
├── data/                 # Datasets utilizados
├── src/                  # Código-fonte dos modelos e otimizações
├── notebooks/            # Análises exploratórias e testes
├── main.py               # Script principal de execução
├── requirements.txt      # Dependências do projeto
└── README.md             # Documentação do projeto
```
## 📊 Datasets Utilizados

- **Iris Dataset**: Classificação de espécies de flores com base em medidas.
- **Boston Housing Dataset**: Regressão para prever valor médio de casas (substituído por California Housing se necessário).

## ⚙️ Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/DarwinML.git
   cd DarwinML
   ```

2. Crie e ative o ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # ou venv\Scripts\activate no Windows
   ```

3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

4. Execute o projeto:
   ```bash
   python main.py
   ```

## 📈 Resultados Esperados

- Evolução da acurácia ou erro ao longo das gerações
- Comparação entre otimização evolutiva e métodos tradicionais
- Visualizações dos melhores indivíduos (modelos)

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou enviar pull requests.

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

