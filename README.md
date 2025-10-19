# Task Management System (TMS)

Sistema de gerenciamento de tarefas construído com **Arquitetura Hexagonal**, Spring Boot 3, PostgreSQL e segurança OAuth2/JWT.

## 🎯 Objetivo do Projeto

Este projeto é uma **vitrine profissional** que demonstra:
- Arquitetura Hexagonal (Ports & Adapters)
- Segurança moderna (OAuth2 Resource Server + JWT stateless)
- TDD (Test-Driven Development) com cobertura ≥ 80%
- Controle de migrations com Flyway
- Documentação completa bilíngue (PT-BR/EN)

## 🛠️ Tecnologias

| Categoria       | Tecnologia                         |
|-----------------|------------------------------------|
| Linguagem       | Java 21                            |
| Framework       | Spring Boot 3.3.5                  |
| Banco de Dados  | PostgreSQL 16                      |
| Containerização | Docker & Docker Compose            |
| Migrations      | Flyway                             |
| Testes          | JUnit 5, ArchUnit                  |
| Segurança       | OAuth2 Resource Server + JWT       |

## 🚀 Como Rodar

### Pré-requisitos
- Java 21
- Docker e Docker Compose
- Maven (ou usar mvnw incluído)

### Passo a Passo

1. **Clone o repositório:**
```bash
git clone <seu-repo>
cd task-management-system
```
2. **Suba o PostgreSQL:**
```bash
docker compose up -d
```
3. **Rode a aplicação:**
```bash
./mvnw spring-boot:run
```
4. **Acesse:**
```
http://localhost:8080
```

## 🧪 Executar Testes

```bash
./mvnw test
```

## 📁 Estrutura do Projeto

```
src/main/java/com/taskmanagement/tms/
├── domain/              # Núcleo (regras de negócio)
├── application/         # Casos de uso
├── adapter/             # Adaptadores (REST, JPA)
└── config/              # Configurações
```

## 📚 Documentação

Em construção...

## 📖 Aprendizados

Este projeto segue o método **Learn-Build-Reflect (LBR)**.  
Aprendizados documentados em [docs/learnings.md](docs/learnings.md).

## 📝 Licença

MIT License