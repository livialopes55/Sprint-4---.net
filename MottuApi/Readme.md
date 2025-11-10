# MottuAPI - Sprint 4 (Advanced Business Development with .NET)

Este projeto é uma API RESTful desenvolvida em **.NET 8**, com foco em boas práticas de arquitetura, documentação Swagger, conexão com banco de dados no **Azure SQL** e deploy no **Azure Web App**.

A aplicação permite o cadastro e consulta de motos e localizações, seguindo o modelo de negócio definido na sprint.

---

## Tecnologias Utilizadas

- .NET 8 Web API
- Entity Framework Core
- Azure SQL Database
- Docker (para containerização)
- Swagger / Swashbuckle
- xUnit (Testes unitários)
- API Versioning
- Autenticação JWT

---

## Requisitos da Sprint e Implementações

| Item | Descrição | Status |
|------|-----------|-------|
| **Health Check** | Endpoint para verificar a saúde da aplicação (`/health`) | ✅ Implementado |
| **Versionamento da API** | Versionamento por URL (`/v1/...`) | ✅ Implementado |
| **Segurança** | Utilização de autenticação por **JWT** | ✅ Implementado |
| **ML.NET** | Endpoint com Machine Learning | ❌ Não implementado nesta sprint |
| **Testes Unitários** | Testes com xUnit na lógica principal | ✅ Implementado |
| **Swagger Documentado** | Documentação completa da API | ✅ Implementado |
| **README Completo** | Instruções de uso e execução | ✅ Implementado |

> **Observação:**O requisito de ML.NET não foi implementado nesta sprint. Todos os demais itens obrigatórios foram concluídos.

---

## Configuração do Banco de Dados (Azure SQL)

No arquivo `appsettings.json`, atualize a connection string conforme o banco criado no Azure:

```
"ConnectionStrings": {
    "SqlServer": "Server=tcp:SEU_SERVIDOR.database.windows.net,1433;Initial Catalog=mottudb;User ID=sqladmin;Password=SUA_SENHA;Encrypt=True;"
}
```

---

## ▶️ Executando o Projeto Localmente

```bash
git clone https://github.com/livialopes55/Sprint4---Devops.git
cd MottuApi
dotnet restore
dotnet run
```

Após iniciar, acesse:

```
https://localhost:7203/swagger
```

---

## Executando Testes

```bash
cd MottuApi.Tests
dotnet test
```

## Equipe

| Nome | RM |
| ------| ------|
| **Lívia Lopes * * | 556281 |
| **Henrique Pecora * * | 556612 |
| **Santhiago de Gobbi** | 98420 |

---

## Observações Finais

Este projeto foi desenvolvido como parte da disciplina **Advanced Business Development with .NET** durante o 4º Sprint da FIAP.

