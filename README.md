# GED - Infraestrutura Docker

Este repositório contém a configuração de infraestrutura necessária para executar o sistema **GED (Gerenciamento Eletrônico de Documentos)** utilizando **Docker Compose**.

A aplicação é composta por dois serviços principais:

* **Backend** – API REST desenvolvida em **Spring Boot**
* **Frontend** – Aplicação **Angular**
* **Banco de dados** – **PostgreSQL**

O Docker Compose orquestra todos os containers permitindo subir o ambiente completo com apenas um comando.

---

# Arquitetura

```
Frontend (Angular)
        │
        ▼
Backend (Spring Boot API)
        │
        ▼
PostgreSQL
```

Todos os serviços são executados em containers Docker e se comunicam através da rede interna do Docker.

---

# Estrutura do Projeto

```
ged-docker
│
├── docker-compose.yml
│
├── ged-backend
│   ├── Dockerfile
│   └── (projeto Spring Boot)
│
└── ged-frontend
    ├── Dockerfile
    └── (projeto Angular)
```

---

# Requisitos

Para executar o projeto é necessário possuir instalado:

* Docker
* Docker Compose

Verificar instalação:

```
docker --version
docker compose version
```

---

# Clonando os Repositórios

Caso os projetos estejam em repositórios separados, clone-os dentro da pasta da infraestrutura.

```
git clone https://github.com/seuusuario/ged-backend backend
git clone https://github.com/seuusuario/ged-frontend frontend
```

---

# Build do Backend

Antes de iniciar os containers, é necessário gerar o **arquivo JAR** do backend.

Dentro da pasta do backend:

```
mvn clean package
```

Isso irá gerar o arquivo:

```
target/*.jar
```

Este arquivo será utilizado pelo Dockerfile para executar a aplicação.

---

# Executando o Projeto

Na raiz do projeto execute:

```
docker compose up --build
```

Este comando irá:

1. Criar as imagens do **backend** e **frontend**
2. Baixar a imagem do **PostgreSQL**
3. Criar os containers
4. Iniciar todos os serviços

---

# Acessos da Aplicação

### Frontend

```
ht
```
