# 🏠 Pipeline de Detecção de Fraudes em Transações Imobiliárias

> Pipeline automatizado de IA que combina **PostgreSQL**, **LangChain** e **LLM (Llama 3)** para identificar padrões suspeitos em transações financeiras do setor imobiliário.

---

## 📌 Sobre o Projeto

Este projeto implementa um pipeline de ponta a ponta para detecção de fraudes em transações imobiliárias. A solução utiliza regras de negócio aplicadas via SQL para filtrar transações suspeitas e, em seguida, um modelo de linguagem (LLM) para gerar análises detalhadas de cada caso em linguagem natural.

### Casos de fraude detectados

- 💰 Transações com valor acima de R$ 1.000.000
- 🔁 Cancelamentos após conclusão de transação
- ⚡ Múltiplas transações no mesmo imóvel em menos de 30 dias

---

## 🧱 Arquitetura do Pipeline

```
CSV (dados brutos)
      │
      ▼
PostgreSQL (Docker)
      │
      ▼
Consulta SQL (regras de negócio)
      │
      ▼
LangChain + Llama 3 (via Ollama)
      │
      ▼
projeto5-analise.csv (relatório de insights)
```

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Função |
|---|---|
| Python 3.12 | Linguagem principal |
| PostgreSQL 16.1 | Banco de dados relacional |
| Docker | Containerização do banco |
| LangChain | Orquestração do LLM |
| Ollama + Llama 3 | Modelo de linguagem local |
| pandas + SQLAlchemy | Carga e manipulação de dados |
| DVC | Versionamento dos dados |
| python-dotenv | Gerenciamento de variáveis de ambiente |

---

## 📁 Estrutura do Projeto

```
projetoFR/
├── data/
│   ├── raw/                          # Dados de entrada (versionados pelo DVC)
│   │   ├── dsa_clientes.csv.dvc
│   │   ├── dsa_imoveis.csv.dvc
│   │   ├── dsa_transacoes_financeiras.csv.dvc
│   │   └── dsa_historico_transacoes.csv.dvc
│   └── output/                       # Resultado da análise (versionado pelo DVC)
│       └── projetoFR-analise.csv.dvc
├── sql/
│   └── ProjetoFR-01-Tabelas.sql      # DDL do banco de dados
├── src/
│   ├── ProjetoFR-02-CriaTabelas.py   # Criação das tabelas no PostgreSQL
│   ├── ProjetoFR-03-CarregaDados.py  # Carga dos CSVs para o banco
│   ├── ProjetoFR-04-ExecutaLLM.py    # Análise com LLM e geração do relatório
│   └── ProjetoFR-05-Executa-Pipeline.py  # Orquestrador do pipeline completo
├── .env.example                      # Variáveis de ambiente necessárias
├── .gitignore
├── .dvcignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Como Executar

### Pré-requisitos

- [Python 3.12](https://www.python.org/downloads/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Ollama](https://ollama.com/) com o modelo Llama 3 instalado:
  ```bash
  ollama pull llama3
  ```
- [Conda](https://docs.conda.io/en/latest/) (recomendado para gerenciar o ambiente)

### 1. Clone o repositório

```bash
git clone https://github.com/JulioCProgramador/projetoFR.git
cd projetoFR
```

### 2. Crie e ative o ambiente virtual

```bash
conda create --name projetoFR python=3.12
conda activate projetoFR
conda install pip
pip install -r requirements.txt
```

### 3. Configure as variáveis de ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env` com suas credenciais:

```env
DB_NAME=seu_banco
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
DB_HOST=localhost
DB_PORT=5553
```

### 4. Execute o pipeline

```bash
python src/ProjetoFR-05-Executa-Pipeline.py
```

O pipeline irá automaticamente:
1. Criar e iniciar o container Docker com o PostgreSQL
2. Criar as tabelas no banco de dados
3. Carregar os dados dos CSVs
4. Executar a análise com o LLM
5. Gerar o relatório `data/output/projetoFR-analise.csv`
6. Destruir o container ao final

---

## 🗄️ Modelo de Dados

```
clientes ──────────────────────────────────────────────────────┐
  id_cliente (PK)                                               │
  nome, email, cidade, estado, cep                              │
                                                                │
imoveis ────────────────────────────────────────────────────┐  │
  id_imovel (PK)                                             │  │
  endereco, cidade, estado, cep, descricao                   │  │
                                                             │  │
transacoes_financeiras ─────────────────────────────────────┘──┘
  id_transacao (PK)
  id_cliente (FK), id_imovel (FK)
  valor, data_transacao, tipo_transacao, status
          │
          │
historico_transacoes
  id_historico (PK)
  id_transacao (FK)
  data_modificacao, descricao
```

---

## 📊 Versionamento de Dados com DVC

Os dados são versionados com DVC e não são armazenados no GitHub. Para baixar os dados (se você tiver acesso ao remote configurado):

```bash
dvc pull
```

---

## 🔒 Segurança

- Credenciais do banco de dados são gerenciadas via `.env` — **nunca commitadas**
- O arquivo `.env.example` documenta as variáveis necessárias sem expor valores reais
- Dados sensíveis (clientes, valores financeiros) são versionados via DVC, fora do Git

---

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais e de portfólio.
