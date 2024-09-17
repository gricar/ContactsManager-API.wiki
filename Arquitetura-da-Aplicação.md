- Event Storming
- Clean Architecture (DDD): Camadas de WebAPI, Infrastructure, Domain, Application Logistics.
- Diagrama Entidade Relacional (DER): Banco de Dados SQL Server -> Definir relacionamentos entre entidades

### Princípios SOLID

1 Single Responsibility Principle (SRP)
Cada classe ou módulo deve ter uma única responsabilidade.
No contexto da API:
- O controlador deve lidar apenas com a requisição e delegar a lógica de negócios.
- A lógica de negócios reside em casos de uso na camada de Application.
- O acesso a dados deve ser tratado exclusivamente pelos repositórios na camada de Infrastructure.

2 Open/Closed Principle (OCP)
O sistema deve estar aberto para extensão, mas fechado para modificação.
- Interfaces para definir abstrações e injeção de dependências para permitir novas implementações sem alterar o código existente.

3 Liskov Substitution Principle (LSP)
- Objetos de uma classe derivada devem ser substituíveis por objetos da classe base sem quebrar o sistema.

4 Interface Segregation Principle (ISP)
- Interfaces devem ser pequenas e específicas, evitando a obrigatoriedade de implementar métodos desnecessários.
- Crie interfaces distintas para diferentes responsabilidades (ex: IContatoRepository para persistência de contatos).