O projeto segue as práticas do Domain-Driven Design (DDD) e Clean Architecture, resultando em uma arquitetura bem-organizada e resiliente a mudanças.

* **DDD (Domain-Driven Design)**: O modelo de domínio foi cuidadosamente estruturado para capturar as regras de negócio de forma explícita. Isso significa que as operações de criação e atualização de contatos são definidas de acordo com as regras do domínio, encapsulando a lógica diretamente nas entidades.

* **Clean Architecture**: A API é separada em camadas, permitindo baixo acoplamento e alta coesão entre as diferentes partes do sistema:

    - **Camada de Domínio**: Contém entidades e regras de negócio.
    - **Camada de Aplicação**: Inclui os casos de uso e serviços necessários para realizar operações do sistema.
    - **Camada de Infraestrutura**: Gerencia a persistência dos dados e as interações externas.

![DDD!](https://miro.medium.com/v2/resize:fit:640/format:webp/1*sura91gPMoCjPNvZWsAO_g.png "Clean Architecture design pattern")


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