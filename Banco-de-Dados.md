# Migrations
Para garantir que o banco de dados esteja atualizado com as últimas alterações do modelo, é necessário executar as migrations.

No Terminal/Powershell, navegue até o diretório onde está o projeto de `Persistence`, que contém a lógica de acesso a dados:

1. Criar uma Migration: `dotnet ef migrations add MigrationName --startup-project ..\Contacts37.API`
1. Atualizar o Banco de Dados: `dotnet ef database update --startup-project ..\Contacts37.API`