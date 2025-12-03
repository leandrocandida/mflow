# MLflow Tracking Server

Servidor MLflow completo com PostgreSQL como backend store e MinIO (S3-compatible) para armazenamento de artifacts, permitindo rastreamento centralizado de experimentos de Machine Learning.

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Configuração](#configuração)
- [Uso](#uso)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Comandos Úteis](#comandos-úteis)
- [Exemplos](#exemplos)
- [Troubleshooting](#troubleshooting)
- [Contribuindo](#contribuindo)

## 🎯 Visão Geral

Este projeto fornece uma infraestrutura completa para rastreamento de experimentos de Machine Learning usando MLflow, com:

- **MLflow Server v2.19.0**: Interface web e API para tracking
- **PostgreSQL 15**: Armazenamento de metadados (runs, parâmetros, métricas)
- **MinIO**: Armazenamento S3-compatible para artifacts (modelos, plots, arquivos)
- **Docker Compose**: Orquestração simplificada de todos os serviços

## 🏗️ Arquitetura

```
┌─────────────────┐
│   MLflow UI     │ 
│  localhost:5001 │
└────────┬────────┘
         │
┌────────▼────────────────────────────────┐
│         MLflow Tracking Server          │
│                                         │
│  ┌──────────────┐  ┌─────────────────┐ │
│  │  PostgreSQL  │  │      MinIO      │ │
│  │  (Metadata)  │  │   (Artifacts)   │ │
│  │  port: 5432  │  │  port: 9000/1   │ │
│  └──────────────┘  └─────────────────┘ │
└─────────────────────────────────────────┘
         ▲
         │
┌────────┴────────┐
│  Python Client  │
│  mlflow.log_*() │
└─────────────────┘
```

## 📦 Pré-requisitos

- Docker >= 20.10
- Docker Compose >= 2.0
- Python >= 3.8 (para clientes)
- 2GB de espaço em disco
- Portas disponíveis: 5001, 5432, 9000, 9001

## 🚀 Instalação

### 1. Clone o repositório

```bash
git clone <seu-repositorio>
cd mlflow-server
```

### 2. Configure as variáveis de ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env` com suas configurações:

```env
# PostgreSQL
POSTGRES_USER=postgres
POSTGRES_PASSWORD=sua_senha_segura
POSTGRES_DB=postgres

# MinIO
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_ACCESS_KEY=sua_senha_segura
MLFLOW_S3_ENDPOINT=http://minio:9000
```

### 3. Inicie os serviços

```bash
docker-compose up -d
```

### 4. Verifique o status

```bash
docker-compose ps
```

Todos os serviços devem estar com status `Up`.

## ⚙️ Configuração

### Acessos

- **MLflow UI**: http://localhost:5001
- **MinIO Console**: http://localhost:9001
  - Usuário: valor de `MINIO_ACCESS_KEY`
  - Senha: valor de `MINIO_SECRET_ACCESS_KEY`
- **PostgreSQL**: localhost:5432

### Configuração de Proxy (Opcional)

Se você estiver atrás de um proxy corporativo, configure antes de fazer o build:

```bash
export HTTP_PROXY=http://usuario:senha@proxy.exemplo.com:porta
export HTTPS_PROXY=http://usuario:senha@proxy.exemplo.com:porta
export NO_PROXY=localhost,127.0.0.1
```

## 📖 Uso

### Cliente Python

#### Instalação

```bash
pip install mlflow==2.19.0
```

#### Exemplo Básico

```python
import mlflow

# Configurar o servidor remoto
mlflow.set_tracking_uri("http://localhost:5001")
mlflow.set_experiment("meu-experimento")

# Iniciar um run
with mlflow.start_run():
    # Log de parâmetros
    mlflow.log_param("learning_rate", 0.01)
    mlflow.log_param("epochs", 100)
    
    # Treinar modelo
    # ... seu código ...
    
    # Log de métricas
    mlflow.log_metric("accuracy", 0.95)
    mlflow.log_metric("loss", 0.05)
    
    # Log de modelo
    mlflow.sklearn.log_model(model, "model")
```

#### Autolog (Recomendado)

```python
import mlflow
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split

mlflow.set_tracking_uri("http://localhost:5001")
mlflow.set_experiment("sklearn-autolog")

# Ativar autolog para sklearn
mlflow.sklearn.autolog()

# Treinar modelo (tudo será logado automaticamente!)
with mlflow.start_run():
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
    
    clf = RandomForestClassifier(n_estimators=100)
    clf.fit(X_train, y_train)
    
    # Métricas, parâmetros e modelo são logados automaticamente
```

### Cliente de Outros Servidores

Para enviar experimentos de outros servidores:

```python
# No servidor remoto
import mlflow

# Substitua pelo IP/hostname do servidor MLflow
mlflow.set_tracking_uri("http://IP_DO_SERVIDOR:5001")

# Resto do código permanece igual
with mlflow.start_run():
    # ... seu código ...
```

## 📁 Estrutura do Projeto

```
mlflow-server/
├── docker-compose.yml       # Orquestração dos serviços
├── .env                     # Variáveis de ambiente (não versionado)
├── .env.example             # Exemplo de configuração
├── README.md                # Este arquivo
│
├── mlflow/                  # Configuração do MLflow
│   ├── Dockerfile           # Imagem customizada do MLflow
│   ├── requirements.txt     # Dependências Python
│   └── wheels/              # Wheels pré-baixados (offline install)
│
├── postgres/                # Configuração do PostgreSQL
│   └── init.sql             # Script de inicialização do DB
│
├── minio/                   # Configuração do MinIO
│   └── create-bucket.sh     # Script para criar bucket
│
├── tests/                   # Exemplos e testes
│   ├── train.py             # Exemplo de treinamento
│   ├── test_mlflow.py       # Teste de conexão
│   └── requirements.txt     # Dependências para testes
│
└── docs/                    # Documentação adicional
    └── architecture.md      # Detalhes da arquitetura
```

## 🔧 Comandos Úteis

### Docker Compose

```bash
# Iniciar serviços
docker-compose up -d

# Parar serviços
docker-compose down

# Ver logs
docker-compose logs -f
docker-compose logs -f mlflow

# Reiniciar um serviço
docker-compose restart mlflow

# Reconstruir imagens
docker-compose build --no-cache
docker-compose up -d --build

# Remover tudo (incluindo volumes)
docker-compose down -v
```

### MLflow CLI

```bash
# Ver runs de um experimento
docker exec mlflow_server mlflow experiments search

# Servir um modelo
docker exec mlflow_server mlflow models serve -m runs:/<RUN_ID>/model -p 5002

# Exportar experimento
docker exec mlflow_server mlflow experiments export -x <EXPERIMENT_ID> -o /tmp/export
```

### Backup

#### Backup do PostgreSQL

```bash
# Criar backup
docker exec postgres pg_dump -U postgres postgres > backup_$(date +%Y%m%d_%H%M%S).sql

# Restaurar backup
docker exec -i postgres psql -U postgres postgres < backup_20231127_153000.sql
```

#### Backup do MinIO

```bash
# Copiar bucket
docker run --rm --network mlflow-server_default \
  -v $(pwd)/minio-backup:/backup \
  --entrypoint sh \
  quay.io/minio/mc -c "\
  mc alias set minio http://minio:9000 minioadmin minioadmin && \
  mc mirror minio/mlflow /backup"
```

## 💡 Exemplos

### Exemplo 1: Random Forest com Autolog

Veja o arquivo completo em [`tests/train.py`](tests/train.py):

```python
import mlflow
import pandas as pd
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

mlflow.set_tracking_uri("http://localhost:5001")
mlflow.set_experiment("random-forest-churn")

# Ativar autolog
mlflow.sklearn.autolog()

# Carregar dados
df = pd.read_csv("data/abt.csv")
X = df.drop("target", axis=1)
y = df["target"]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

# Treinar modelo
with mlflow.start_run():
    clf = RandomForestClassifier(n_estimators=500, min_samples_leaf=35)
    clf.fit(X_train, y_train)
    
    # Métricas customizadas
    acc_train = accuracy_score(y_train, clf.predict(X_train))
    acc_test = accuracy_score(y_test, clf.predict(X_test))
    
    mlflow.log_metrics({
        "acc_train": acc_train,
        "acc_test": acc_test
    })
```

### Exemplo 2: Teste de Conexão

Veja [`tests/test_mlflow.py`](tests/test_mlflow.py):

```python
import mlflow

mlflow.set_tracking_uri("http://localhost:5001")

with mlflow.start_run():
    mlflow.log_param("test", "connection")
    mlflow.log_metric("value", 1.0)
    print("✅ Conexão com MLflow estabelecida!")
```

Execute:

```bash
cd tests
python test_mlflow.py
```

## 🐛 Troubleshooting

### Container MLflow reiniciando continuamente

```bash
# Ver logs de erro
docker logs mlflow_server --tail 50

# Possíveis causas:
# 1. PostgreSQL não está pronto
docker logs postgres

# 2. Credenciais erradas no .env
# Verifique POSTGRES_USER e POSTGRES_PASSWORD

# 3. Limpar e recriar
docker-compose down -v
docker-compose up -d
```

### Erro de conexão com PostgreSQL

```bash
# Verificar se PostgreSQL está rodando
docker exec postgres pg_isready

# Testar conexão
docker exec postgres psql -U postgres -c "SELECT version();"

# Verificar se o schema está correto
docker exec mlflow_server mlflow db upgrade postgresql://postgres:postgres@postgres/postgres
```

### MinIO não acessível

```bash
# Verificar logs
docker logs minio

# Testar conectividade
docker exec mlflow_server curl http://minio:9000/minio/health/live

# Recriar bucket
docker-compose restart minio-setup
```

### Erro "Port already in use"

```bash
# Ver qual processo está usando a porta
sudo lsof -i :5001
sudo lsof -i :5432

# Alterar porta no docker-compose.yml
# Exemplo: "5002:5000" ao invés de "5001:5000"
```

### Build falha por timeout de rede

Se estiver atrás de proxy, os wheels já estão pré-baixados em `mlflow/wheels/`. 

Se precisar atualizar:

```bash
cd mlflow
pip download -d wheels mlflow==2.19.0 psycopg2-binary==2.9.9 boto3==1.34.55
```

## 🔒 Segurança

Para ambientes de produção:

1. **Altere as senhas padrão** no `.env`
2. **Use HTTPS** com nginx reverse proxy
3. **Configure autenticação** (Basic Auth, OAuth, SSO)
4. **Limite acesso de rede** com firewall
5. **Backup regular** do PostgreSQL e MinIO
6. **Use volumes persistentes** em storage confiável

Exemplo de nginx com autenticação:

```nginx
server {
    listen 443 ssl;
    server_name mlflow.suaempresa.com;
    
    ssl_certificate /etc/ssl/cert.pem;
    ssl_certificate_key /etc/ssl/key.pem;
    
    auth_basic "MLflow";
    auth_basic_user_file /etc/nginx/.htpasswd;
    
    location / {
        proxy_pass http://localhost:5001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-funcionalidade`)
3. Commit suas mudanças (`git commit -am 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 📧 Contato

Para dúvidas ou sugestões, abra uma issue no repositório.

## 🙏 Agradecimentos

- [MLflow](https://mlflow.org/) - Plataforma open source para ML lifecycle
- [MinIO](https://min.io/) - Object storage S3-compatible
- [PostgreSQL](https://www.postgresql.org/) - Banco de dados relacional

---

**Versões:**
- MLflow: 2.19.0
- PostgreSQL: 15-alpine
- MinIO: latest
- Python: 3.11
