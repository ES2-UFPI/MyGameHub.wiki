# Detalhamento dos Módulos
## Camada de Visualização
![image](https://github.com/ES2-UFPI/MyGameHub/assets/116290320/f704c4d5-9b5f-441d-b402-a8ee57c265f7)

A camada de Visualização é dividida em três módulos: Navegação, Contas e Jogos.
Todos esse módulos ficam contidos dentro de uma Visualização Principal, que acompanha o usuário em qualquer instância da aplicação.

O módulo de Navegação é subdividido nas partes Página Inicial, Filtragem e busca, Notificações e Chatbot. Essas partes não necessariamente são separadas umas das outras: elas foram assim divididas porque lidam, cada uma, com conceitos particulares que merecem uma especialização maior. As partes também podem incluir mais de um componente ou página (relacionados entre si). A parte "Filtragem e busca" lida com a navegação pela categoria dos jogos, aplicação de filtros e a busca por um título específico fornecido pelo usuário. As partes de Notificação e Chatbot não constituem páginas completas, mas apenas abas onde o usuário pode ver suas notificações e interagir com outros usuários por meio de mensagens, respectivamente. O módulo de notícias constitui uma página com as notícias mais recentes em relação aos jogos, referentes a lançamentos, anúncios, cenário de e-sports e outras informações relevantes para os fãs de jogos. O módulo de calendário constitui uma página com a data de lançamento dos jogos e promoções vigentes.

O módulo Contas é subdividido nas partes Perfil, Avaliações e Favoritos. A parte de Avaliações é responsável por registrar (em ordem cronológica) as classificações e resenhas do usuário. O Perfil é responsável por exibir informações do usuário e configurações, além dos seus jogos registrados como "Favoritos".

O módulo Jogos é subdividido em Descrição, Lista de Desejos, Reviews e Recomendações. A parte de Descrição exibe informações dos jogos, como gênero, sinopse, preço e requisitos mínimos. A lista de desejos constitui uma página relativa aos jogos que ainda não foram jogados pelo usuário e que são de seu interesse. As Reviews e Recomendações são uma parte que não constituem uma página completa e que contam com as avaliações já feitas do jogo, além das recomendações de outros jogos baseadas nessas avaliações.

Os módulos não se comunicam diretamente entre si, porém partes do mesmo módulo podem interagir umas com as outras sem um intermediário. A comunicação entre módulos diferentes, caso necessário, se dá pelo intermédio da Visualização Principal

## Camada Lógica
![image](https://github.com/ES2-UFPI/MyGameHub/assets/116290320/3ac0267a-4083-4a76-a2ea-689ffba4df97)

Na arquitetura da aplicação, os módulos da camada Lógica representam as classes de dados mais significativas. Cada módulo gerencia a lógica inerente à sua classe de dados correspondente. Esses módulos integram uma estrutura lógica abrangente, cuja função é encaminhar as operações e verificações necessárias para os módulos apropriados. Após a execução dessas tarefas, a estrutura se encarrega de facilitar a comunicação entre a camada de Lógica e as outras camadas, seja a de Visualização ou a de Dados, além de coletar os resultados oriundos dos diversos módulos.

## Camada de Dados 

**Descrição Geral**:
A Camada de Dados do MyGameHub é fundamental para o desempenho e a escalabilidade do sistema. Ela é projetada para lidar com uma variedade de operações de dados, desde o armazenamento de informações de usuário até a gestão de dados complexos de jogos e interações do chatbot. Esta camada garante a integridade, segurança e disponibilidade dos dados ao longo de todo o aplicativo.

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

No MyGameHub, a separação clara entre as diferentes responsabilidades de nossa aplicação web é crucial para sua escalabilidade e manutenção. Isso é alcançado através da adoção do padrão Modelo-Visão-Controlador (MVC), uma abordagem arquitetural que divide a aplicação em três componentes principais, cada um com um papel distinto:

- **Modelo** (Model):
O Modelo gerencia os dados fundamentais e as regras de negócio do sistema. Ele responde às solicitações de informações do Controlador, como dados de usuário, informações de jogos e resultados de análise de reviews, processa essas informações conforme necessário e então envia de volta os dados requeridos. O Modelo é completamente independente da interface do usuário ou da lógica de apresentação, o que permite que as informações possam ser reutilizadas em diferentes contextos e interfaces.
- **Visão** (View):
A Visão é a representação visual dos dados, a interface com a qual o usuário interage. No MyGameHub, a Visão é construída utilizando o Streamlit, que oferece uma maneira eficiente e elegante de apresentar dados e interações em uma interface web. A Visão também é responsável por capturar as entradas do usuário e enviá-las ao Controlador para processamento.
- **Controlador** (Controller):
O Controlador atua como um intermediário entre o Modelo e a Visão. Ele responde às entradas do usuário, solicitadas através da Visão, manipulando-as e invocando mudanças no Modelo. Após as operações de dados serem concluídas, o Controlador atualiza a Visão para refletir as novas informações ou mudanças de estado. No MyGameHub, o Controlador é essencial para manter a lógica de negócios separada da lógica de apresentação, assegurando que a Visão não contenha lógica que não seja sobre a apresentação, mantendo assim a aplicação organizada e facilitando testes e manutenções.

A adoção do padrão MVC no MyGameHub nos permite não só uma organização lógica dos componentes mas também facilita a extensibilidade da aplicação. Mudanças em um componente podem ser feitas de maneira independente dos outros, o que é ideal para um ambiente em constante evolução como o do desenvolvimento de jogos e plataformas de recomendação.

## Detalhes da Implementação

### Detalhamento dos Módulos do MyGameHub

- **Cliente** (Interface do Usuário)
Descrição: O módulo Cliente no MyGameHub é uma aplicação web desenvolvida com o framework Streamlit, que apresenta uma interface reativa e dinâmica ao usuário. Este módulo é responsável pela apresentação dos dados e pela interação do usuário, incluindo a entrada de dados, visualização de recomendações de jogos, notícias, e interações com o chatbot.
Tecnologia: Utiliza o Streamlit, que permite a rápida construção de interfaces de usuário em Python, com integração direta de elementos de machine learning e processamento de dados.
Padrões de Projeto Utilizados: Observer, para atualizar a interface de usuário conforme o estado dos dados muda, facilitando a reatividade da aplicação.

- **Camada de Lógica** (Serviços de Backend)
**Descrição**: Esta camada encapsula a lógica de negócios do MyGameHub, incluindo a gestão das operações de autenticação, processamento de recomendações de jogos, análise de reviews, e geração de respostas pelo chatbot.
Submódulos:
- Autenticação: Gerencia o registro e o login dos usuários.
- Recomendação de Jogos: Utiliza algoritmos baseados em BERT para analisar e recomendar jogos.
- Análise de Reviews: Aplica técnicas de análise de sentimentos para interpretar as opiniões dos usuários sobre os jogos.
- Chatbot com IA: Emprega o framework Langchain para fornecer respostas baseadas em IA às perguntas dos usuários.
- Tecnologias: Python, bibliotecas de IA como transformers e sistemas de análise de sentimentos.
- Padrões de Projeto Utilizados: MVC, para organizar a API em modelos, visualizações e controladores, assegurando que as responsabilidades se mantenham bem definidas e separadas.

- **Banco de Dados**
Descrição: Responsável por armazenar todas as informações críticas do sistema, como dados de usuários, detalhes dos jogos, reviews, e logs de interação com o chatbot.
Tecnologia: Utiliza PostgreSQL devido à sua robustez, confiabilidade e suporte a grandes volumes de dados.
Padrões de Projeto Utilizados: Repository, para abstrair a lógica de acesso aos dados e facilitar operações como consultas e persistência de dados.

- **Conclusão**
Cada módulo no MyGameHub é projetado para ser altamente coeso e minimamente acoplado aos outros, permitindo que desenvolvimentos, atualizações e manutenção possam ser realizados de forma eficiente e com mínimo impacto nas outras partes do sistema. A escolha de padrões de projeto e tecnologias reflete o compromisso do MyGameHub com a qualidade, a performance e a escalabilidade da plataforma.
