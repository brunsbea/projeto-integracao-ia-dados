# Projeto de Integração de IA com Dados

## Detecção de Ocupação de Ambientes com Sensores IoT

### Sobre o projeto

Este projeto foi desenvolvido como atividade avaliativa do curso SCTEC Aperfeiçoar – Integração de IA com Dados.

O objetivo é utilizar dados coletados por sensores IoT para identificar se um ambiente está ocupado ou desocupado. Essa solução pode ser aplicada em sistemas de automação predial, ajudando a controlar a iluminação e o ar-condicionado de acordo com a presença de pessoas e, assim, evitar o consumo desnecessário de energia.

### Base de dados

Foi utilizado o Occupancy Detection Dataset, composto por informações coletadas por sensores ambientais.

As principais variáveis utilizadas foram:

- `Temperature`: temperatura do ambiente.
- `Humidity`: umidade relativa do ar.
- `Light`: nível de luminosidade.
- `CO2`: concentração de dióxido de carbono.
- `HumidityRatio`: razão de umidade.
- `Occupancy`: indica se o ambiente está ocupado (1) ou desocupado (0).

### Etapas desenvolvidas

O projeto foi dividido em sete etapas:

1. **Análise Exploratória (EDA):** análise das dimensões, tipos de dados, estatísticas e gráficos para conhecer melhor a base.
2. **Limpeza e Tratamento:** verificação de dados duplicados, valores ausentes e identificação de possíveis outliers.
3. **Feature Engineering:** criação da variável `indice_calor_umidade`, calculada pela multiplicação da temperatura pela umidade.
4. **Divisão dos Dados:** separação das variáveis em conjuntos de treinamento e teste, utilizando a proporção de 80% e 20%.
5. **Escalonamento:** aplicação do StandardScaler nos dados utilizados pelo KNN.
6. **Ajuste dos Modelos:** testes com diferentes configurações dos algoritmos KNN e Árvore de Decisão.
7. **Avaliação Final:** comparação dos modelos utilizando a acurácia no conjunto de teste.

### Tecnologias utilizadas

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git e GitHub

### Resultados

Após os testes, os modelos apresentaram os seguintes resultados:

| Modelo | Acurácia no teste |
|---|---:|
| KNN (K=3) | 99,27% |
| Árvore de Decisão (profundidade=3) | 98,83% |

O KNN apresentou o melhor resultado, com acurácia de 99,27%, sendo escolhido como o modelo de melhor desempenho entre os testados.

### Como executar o projeto

Para executar o projeto em sua máquina, siga os passos abaixo:

**1. Clone o repositório:**

```bash
git clone https://github.com/brunsbea/projeto-integracao-ia-dados.git
```

**2. Entre na pasta do projeto:**

```bash
cd projeto-integracao-ia-dados
```

**3. Crie um ambiente virtual:**

```bash
python -m venv .venv
```

**4. Ative o ambiente virtual no Windows:**

```powershell
.venv\Scripts\Activate
```

**5. Instale as dependências:**

```bash
pip install -r requirements.txt
```

**6. Inicie o Jupyter Notebook:**

```bash
jupyter notebook
```

Abra o arquivo `projeto_integracao_ia_dados.ipynb` e execute as células na ordem apresentada.

### Estrutura do projeto

```text
projeto-integracao-ia-dados/
│
├── data/
│   └── occupancy_completo.csv
│
├── projeto_integracao_ia_dados.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

### Possíveis melhorias

Como continuidade do projeto, seria possível testar outros algoritmos de classificação, utilizar novas métricas de avaliação e desenvolver uma aplicação que receba dados dos sensores em tempo real.

### Autoria

Projeto desenvolvido como atividade avaliativa do curso SCTEC Aperfeiçoar – Integração de IA com Dados [T1].