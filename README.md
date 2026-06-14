# 🌿 Carbono API — ESG Carbon Management

API RESTful para Gestão de Sustentabilidade e Emissões de Carbono.

## 🛠️ Tecnologias
- Java 21
- Spring Boot 3.5.14
- Oracle Database
- Flyway
- Spring Security + JWT
- Docker

## ✅ Pré-requisitos
- Docker Desktop instalado
- Java 21 instalado

## 🚀 Como executar

### 1. Clone ou extraia o projeto
```bash
cd carbono-api
```

### 2. Crie o arquivo `.env` na raiz
```env
ORACLE_PASSWORD=sua_senha_aqui
APP_USER=seu_usuario_aqui
APP_USER_PASSWORD=sua_senha_aqui
JWT_SECRET=seu_secret_jwt_aqui
```

### 3. Gere o JAR
```bash
./mvnw clean package -DskipTests
```

### 4. Suba os containers
```bash
docker compose up --build
```

### 5. Acesse a API
Importe a collection no Insomnia:
1. Abra o Insomnia
2. Clique em **Import**
3. Selecione o arquivo 'docs/ESG-Carbon-API-Insomnia.yaml'
4. Todos os endpoints já estarão configurados!