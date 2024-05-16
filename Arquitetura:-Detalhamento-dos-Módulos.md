# Detalhamento dos Módulos
## Camada de Visualização
![image](https://github.com/emiliodl/CEREIA6/assets/116290320/57c4a091-b848-4cf3-bffe-9287ad29fba6)

## Camada de Dados
**Descrição Geral**: A Camada de Dados do CliniMatch é fundamental para o desempenho e a escalabilidade do sistema. Ela é projetada para lidar com uma variedade de operações de dados, desde o armazenamento de informações de usuário até a gestão de dados complexos de ensaios e interações com a equipe de pesquisa. Esta camada garante a integridade, segurança e disponibilidade dos dados ao longo de todo o aplicativo.

**Componentes Principais**:

- **Banco de Dados Relacional** (PostgreSQL):
Função: Armazenar e gerenciar todos os dados estruturados, como registros de usuários, informações de jogos, reviews e metadados de sessão.
Características: Suporte a transações ACID, integridade referencial e consultas complexas. É ideal para garantir a consistência dos dados e suportar operações de leitura e escrita intensivas.

- **ORM** (Object-Relational Mapping):
Tecnologia: SQLAlchemy
Função: Fornecer uma interface de programação de alto nível para interagir com o banco de dados usando objetos Python, em vez de SQL puro. Isso abstrai as operações do banco de dados e facilita a manutenção do código e a migração entre diferentes bancos de dados se necessário.
Características: Suporte a várias bases de dados, migrações de schema e construção de queries seguras contra injeções SQL.

- **Cache de Dados**:
Tecnologia: Feature do próprio Streamlit
Função: Armazenar dados de acesso frequente, como sessões de usuário, datasets, modelos de inteligência artificial e resultados de queries pesadas, para acelerar o desempenho da aplicação.
Características: Armazenamento de dados em memória com alta velocidade de acesso e estruturas de dados avançadas, como listas, hashes e sets.

## Padrões de Projeto

O Modelo-Visão-Controlador (MVC) é um padrão de arquitetura de software que separa a aplicação em três componentes principais, ideal para organizar e gerenciar sistemas complexos como o descrito para auxiliar médicos na escolha de estudos clínicos baseados em informações clínicas de pacientes.

Modelo (Model): Este componente gerencia os dados e as regras de negócio da aplicação. No contexto da aplicação médica, o modelo seria responsável por armazenar e manipular dados como informações do paciente, dados de estudos clínicos, e realizar operações como o filtragem de estudos com base nos critérios médicos fornecidos.

Visão (View): Representa a interface de usuário, onde os dados são apresentados ao usuário de forma visual. Na aplicação médica, isso incluiria as telas que mostram formulários para entrada de dados, listas de estudos clínicos recomendados e detalhes sobre cada estudo, como critérios de inclusão e exclusão.

Controlador (Controller): Funciona como um intermediário entre o modelo e a visão. Ele recebe entradas dos usuários, processa-as (com a ajuda do modelo, quando necessário) e retorna a saída apropriada para a visão. No sistema em questão, o controlador gerenciaria ações como o recebimento dos dados clínicos inseridos pelo médico, a solicitação de atualizações de lista de estudos do modelo, e a passagem desses dados para a visão para exibição.

A escolha do MVC para esta aplicação permite uma clara divisão entre como os dados são manipulados, como são apresentados ao usuário, e como as interações são controladas. Isso não só facilita a manutenção e a expansão futura do sistema como também ajuda a manter o código mais limpo e organizado. Além disso, a separação permite que múltiplas interfaces de usuário possam ser desenvolvidas sobre o mesmo modelo de negócios, proporcionando flexibilidade no design da interface sem afetar a lógica principal do aplicativo.

## Detalhes da Implementação
### Detalhamento dos Módulos do CliniMatch
- Cliente (Interface do Usuário)
Descrição: O módulo Cliente no CliniMatch é uma aplicação web desenvolvida com o framework Streamlit, que apresenta uma interface reativa e dinâmica ao usuário. Este módulo é responsável pela apresentação dos dados e pela interação do usuário, incluindo a entrada de dados e visualização de recomendações de ensaios. Tecnologia: Utiliza o Streamlit, que permite a rápida construção de interfaces de usuário em Python, com integração direta de elementos de machine learning e processamento de dados.
