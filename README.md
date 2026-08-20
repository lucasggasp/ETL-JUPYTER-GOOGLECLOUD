# ETL - Jupyter + Google Cloud

Projeto de ETL (Extract, Transform, Load) desenvolvido em Python com Jupyter Notebook, utilizando BigQuery e Google Cloud para processamento de dados de contratos da **Santander Brasil**.

## 📋 Sobre o Projeto

Este projeto implementa um pipeline ETL que:
- 📥 Extrai dados de contratos em CSV
- 🔄 Transforma e limpa os dados com Pandas
- 📤 Carrega os dados no Google BigQuery
- 🔍 Realiza análises e agregações

**Contexto:** Desenvolvimento como estagiário na Equipe de Data Factory (Santander Brasil)

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.8+**
- **Jupyter Notebook** - Desenvolvimento interativo
- **Pandas** - Manipulação de dados
- **Google BigQuery** - Data warehouse
- **Google Cloud Authentication** - Segurança e acesso

---

## 📦 Instalação

### Pré-requisitos
- Python 3.8+
- Conta Google Cloud com BigQuery habilitado
- Credenciais de serviço do Google Cloud (arquivo JSON)

### Passos

1. **Clone o repositório:**
```bash
git clone https://github.com/lucasggasp/ETL-JUPYTER-GOOGLECLOUD.git
cd ETL-JUPYTER-GOOGLECLOUD
```

2. **Instale as dependências:**
```bash
pip install -r requirements.txt
```

3. **Configure as credenciais:**
   - Baixe seu arquivo de credenciais (`GBQ.json`) do Google Cloud Console
   - Salve na pasta do projeto (não será versionado - está no `.gitignore`)
   - Ou configure uma variável de ambiente:
```bash
   set GBQ_CREDENTIALS_PATH=C:\caminho\para\GBQ.json
```

4. **Abra o Jupyter:**
```bash
jupyter notebook
```

---

## 📁 Estrutura do Projeto
├── notebooks/
│ ├── ETL_contratos.ipynb # Pipeline ETL principal
│ └── analise_dados.ipynb # Análises e dashboards
├── data/
│ ├── raw/ # Dados brutos (CSV)
│ └── processed/ # Dados processados
├── requirements.txt # Dependências do projeto
├── .gitignore # Arquivos ignorados no Git
└── README.md # Este arquivo

---

## 🚀 Como Usar

### Executar o ETL

1. Abra `notebooks/ETL_contratos.ipynb` no Jupyter
2. Configure o caminho do arquivo CSV
3. Defina a tabela de destino no BigQuery
4. Execute as células na ordem:
   - Importar bibliotecas
   - Carregar dados
   - Transformar dados
   - Enviar para BigQuery

### Exemplo de Código

```python
import pandas as pd
import pandas_gbq
from google.oauth2 import service_account

# Carregar credenciais
credentials = service_account.Credentials.from_service_account_file(
    filename='GBQ.json',
    scopes=["https://www.googleapis.com/auth/cloud-platform"]
)

# Ler CSV
df = pd.read_csv('data/raw/contratos.csv')

# Enviar para BigQuery
pandas_gbq.to_gbq(
    df,
    destination_table='seu_projeto.seu_dataset.sua_tabela',
    credentials=credentials,
    if_exists='replace'
)
```

---

## 📊 BigQuery Schema

As tabelas utilizadas seguem o seguinte schema:
data_inicio_vigencia (DATE)
data_termino_vigencia (DATE)
valor_contrato (FLOAT64)
status (STRING)
... (outras colunas conforme necessário)

---

## ⚙️ Variáveis de Ambiente

Crie um arquivo `.env` na raiz (não será versionado):
GBQ_CREDENTIALS_PATH=GBQ.json
GBQ_PROJECT_ID=seu-projeto-gcp
GBQ_DATASET=seu_dataset

---

## 🐛 Troubleshooting

### "ModuleNotFoundError: No module named 'google.oauth2'"
```bash
pip install google-auth google-cloud-bigquery pandas-gbq
```

### "Error converting Pandas column"
Garanta que as colunas de data estão no formato correto:
```python
df['data_inicio_vigencia'] = pd.to_datetime(df['data_inicio_vigencia'])
```

### "Credenciais não encontradas"
Verifique o caminho do arquivo `GBQ.json` ou configure a variável de ambiente.

---

## 📝 Notas

- ⚠️ **Nunca commite o arquivo `GBQ.json`** — ele contém credenciais sensíveis
- 🔐 Use variáveis de ambiente ou arquivos `.env` para credenciais locais
- 📊 Monitore o uso do BigQuery para evitar custos inesperados

---

## 👤 Autor

**Lucas Gomes**  
- 🎓 Engenharia de Controle e Automação (FESA)
- 💼 Estagiário - Santander Brasil
- 📧 [Seu email ou LinkedIn]

---

## 📄 Licença

Este projeto é de uso pessoal e educacional.

---

## 🤝 Contribuições

Sugestões e melhorias são bem-vindas! Abra uma issue ou pull request.

---

**Última atualização:** Agosto 2026
