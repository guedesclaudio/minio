# MinIO - Guia de Instalação e Execução

Este projeto utiliza o [MinIO](https://min.io/) como servidor de armazenamento de objetos compatível com S3.

## Pré-requisitos

- Docker instalado ([Guia de instalação](https://docs.docker.com/get-docker/))
- Docker Compose instalado ([Guia de instalação](https://docs.docker.com/compose/install/))

## Passo a Passo

### 1. Clone o repositório

```bash
git clone <URL_DO_REPOSITORIO>
cd <nome_do_repositorio>
```

### 2. Configure as variáveis de ambiente

Crie um arquivo `.env` com as seguintes variáveis:

```env
MINIO_ROOT_USER=admin
MINIO_ROOT_PASSWORD=admin123
```

> **Altere as credenciais para maior segurança em produção.**

### 3. Inicie o MinIO com Docker Compose

```bash
docker-compose up -d
```

### 4. Acesse o painel do MinIO

Abra o navegador e acesse: [http://localhost:9000](http://localhost:9000)

Faça login com as credenciais definidas no `.env`.

### 5. Parar o serviço

```bash
docker-compose down
```

## Referências

- [Documentação Oficial MinIO](https://docs.min.io/)
- [Documentação Docker Compose](https://docs.docker.com/compose/)
