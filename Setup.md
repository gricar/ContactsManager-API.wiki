- **Configuração do Ambiente de Desenvolviment**o: Passo a passo para configurar o projeto localmente (instalação do .NET SDK 8, banco de dados, dependências, etc.).
- **Banco de Dados**: Instruções sobre como configurar o banco de dados e rodar as migrações iniciais.
- **CI/CD**: Explicação de como o pipeline de integração contínua (CI) e entrega contínua (CD) foi configurado (ex: GitHub Actions, Azure DevOps).

<details>
  <summary><strong>Executando o projeto</strong></summary>

  - É necessário ter o `Docker` e o [`Docker Compose`](https://docs.docker.com/compose) instalado em sua máquina.

  - Clone o projeto: `git clone https://github.com/gricar/ContactManager-API.git`.

  - Entre na pasta do projeto: `cd ContactsManagement`.

  - Restaure as dependências: `dotnet restore`.
  
  - Entre na pasta do projeto: `cd Database` e execute o **script** para iniciar o Docker Compose: `docker-compose up -d --build`.
</details>
