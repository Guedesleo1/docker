# 📘 Full Cycle 4.0 – Módulo Docker e Containers

Este repositório é um resumo do **módulo Docker e Containers** do curso Full Cycle 4.0, cobrindo desde conceitos básicos até boas práticas, com exemplos práticos para desenvolvimento Node.js.

---

## 🐳 Introdução

O módulo aborda:

- Conceitos de **containers** vs máquinas virtuais.
- Criação e gerenciamento de **imagens Docker**.
- Orquestração de **containers** com Docker Compose.
- Boas práticas para **segurança e performance**.

---

## 📌 Conteúdo

### 1️⃣ Conceitos Fundamentais

- Containers isolam processos sem precisar de VM.
- Docker Engine, imagens, containers e registries.
- Arquitetura de containers e isolamento de recursos.

### 2️⃣ Instalação e Primeiros Passos

```bash
docker --version
docker run hello-world
```

### 3️⃣ Trabalhando com Containers

```bash
docker run -it ubuntu bash
docker run -d -p 8080:80 nginx
docker ps
docker ps -a
docker stop <container_id>
docker rm <container_id>
```

### 4️⃣ Imagens Docker

```bash
docker pull node:22-slim

- Criar imagens próprias com Dockerfile.
- Otimizar imagens usando slim ou alpine.
```

### 5️⃣ Dockerfile Básico

```dockerfile
FROM node:22.8.0-slim

# Instala dependências

RUN apt update && apt install -y curl \
 && rm -rf /var/lib/apt/lists/\* \
 && npm install -g nodemon

# Usuário não-root

USER node

# Diretório de trabalho

WORKDIR /home/node/app

# Copiar arquivos de dependências

COPY --chown=node:node package\*.json ./
RUN npm install

# Copiar restante da aplicação

COPY --chown=node:node . .

# Expor porta do app

EXPOSE 3000

# Comando default para desenvolvimento

CMD ["nodemon", "src/index.js"]
```

### 6️⃣ Volumes e Bind Mounts

```bash
docker volume create meu-volume
docker run -v meu-volume:/data -it ubuntu

docker run -v $(pwd):/home/node/app -it node bash
```

7️⃣ Docker Compose

```yaml
version: "3.8"
services:
  app:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - .:/app
    depends_on:
      - db

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root
```

```bash
docker compose up -d
docker compose down
```
