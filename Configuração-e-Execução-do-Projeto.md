## Pré-requisitos
* [.NET SDK 8.0](https://dotnet.microsoft.com/download/dotnet/8.0) ou superior
* [SQL Server](https://www.microsoft.com/en-us/sql-server)
* [.NET Core CLI Tool](https://learn.microsoft.com/en-us/ef/core/get-started/overview/install#get-the-net-core-cli-tools)

## Passos para Executar

  - Clone o projeto: `git clone https://github.com/gricar/ContactManager-API.git`

  - Entre na pasta do projeto: `cd ContactsManagement-API`

  - Restaure as dependências: `dotnet restore`

  - Navegue até a pasta da camada de `Persistence`
  
  - Execute o **script** para atualizar o banco de dados local: `dotnet ef database update --startup-project ..\Contacts37.API`

  - Execute o projeto localmente no terminal: `dotnet run --project Contacts37.API`

  - Acesse no navegador a documentação da API: [http://localhost:5070/swagger/index.html](http://localhost:5070/swagger/index.html)