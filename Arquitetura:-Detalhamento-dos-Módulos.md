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
![image](https://github.com/ES2-UFPI/MyGameHub/blob/master/src/images/logica.png)

Na arquitetura da aplicação, os módulos da camada Lógica representam as classes de dados mais significativas. Cada módulo gerencia a lógica inerente à sua classe de dados correspondente. Esses módulos integram uma estrutura lógica abrangente, cuja função é encaminhar as operações e verificações necessárias para os módulos apropriados. Após a execução dessas tarefas, a estrutura se encarrega de facilitar a comunicação entre a camada de Lógica e as outras camadas, seja a de Visualização ou a de Dados, além de coletar os resultados oriundos dos diversos módulos.

Na camada lógica do MyGameHub, temos uma série de componentes críticos que trabalham juntos para processar a lógica de negócios central da plataforma. Cada componente possui responsabilidades específicas:

- Usuário:
Gerencia todas as operações relacionadas aos usuários, incluindo autenticação, registro, manutenção de perfis e preferências do usuário.
Integra-se com o sistema de autenticação e autorização para garantir que os acessos e atividades sejam seguros e conforme as permissões do usuário.

- Jogos:
Este módulo cuida de todos os dados e operações associados aos jogos no MyGameHub, incluindo catálogo de jogos, metadados, estados de jogos e histórico de interações do usuário com os jogos.
Inclui funcionalidades como a busca e filtro de jogos, além de manter as informações de jogos atualizadas e acessíveis.

- Avaliações:
Responsável por coletar, armazenar e processar avaliações de jogos feitas pelos usuários.
Aplica técnicas de processamento de linguagem natural para análise de sentimentos e agregação de feedback de usuário, contribuindo para os sistemas de classificação e recomendação.

- Notícias:
Conecta-se a APIs externas para trazer as últimas notícias do mundo dos jogos.
Filtra e distribui notícias relevantes e atualizações aos usuários com base em seus interesses e comportamento de navegação.

- Assistente:
Incorpora o chatbot do MyGameHub, proporcionando assistência interativa e respostas a consultas dos usuários em tempo real.
Utiliza modelos de IA Generativa como o GPT-4 e técnicas de processamento de linguagem natural. Ademais, é possível o acompanhamento de métricas e custo com auxílio da ferramenta LangSmith. Essa visibilidade visa a capacitar aplicativos mais robustos e econômicos.

O módulo API é o ponto central de comunicação para os componentes da lógica, facilitando o acesso e o fluxo de dados entre a camada de lógica e as demais camadas do sistema. Ele atua como uma interface que abstrai a complexidade das operações de backend, proporcionando uma maneira padronizada e segura para a camada de visualização interagir com a lógica de negócios.

O LangSmith é um recurso adicional que melhora a capacidade do Assistente, oferecendo funcionalidades avançadas de processamento de linguagem natural para otimizar a comunicação do chatbot e torná-la mais natural e eficiente.

Esta camada lógica é projetada para ser altamente modular, permitindo escalabilidade e facilitando a manutenção e a expansão futura da plataforma MyGameHub.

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

No MyGameHub, garantir uma clara separação entre as diferentes responsabilidades de nossa aplicação web é crucial para sua escalabilidade e manutenção. Isso é efetivamente alcançado através da adoção do Padrão Facade, uma abordagem arquitetural que encapsula sistemas complexos em uma interface simplificada, dividindo a aplicação de forma que as interações com sistemas complexos sejam mais gerenciáveis e menos propensas a erros:

### **Facade**:

A Facade atua como uma interface simplificada para um ou mais sistemas subjacentes complexos, oferecendo um ponto de acesso fácil para a lógica de negócios ou operações do sistema. No MyGameHub, a Facade gerencia as interações entre a interface do usuário e o processamento de dados, como carregamento e análise de dados do jogo, manipulação de modelos de aprendizado de máquina para recomendação de jogos, ou análise de sentimentos de reviews. Esta abordagem permite uma comunicação eficiente e descomplicada entre os componentes de alto nível e os sistemas de backend.

- **Subsistemas**:

Os Subsistemas compreendem as partes complexas do sistema que requerem encapsulamento. No MyGameHub, isso inclui o gerenciamento de base de dados, operações de machine learning, e APIs externas que são integradas para enriquecer a plataforma. Cada subsistema é complexo por si só, mas acessível através da Facade, que abstrai as complexidades e fornece uma forma mais limpa e simples de interagir com esses subsistemas.

- **Interface de Usuário**:

A Interface de Usuário no MyGameHub, construída usando tecnologias como o Streamlit, interage com a Facade em vez de comunicar-se diretamente com os subsistemas. Isso não só facilita a manutenção do código, ao isolar a lógica de interface do usuário das complexidades dos processos de negócios, mas também melhora a experiência do usuário, proporcionando uma interface clara e responsiva.

A adoção do Padrão Facade no MyGameHub facilita a extensibilidade da aplicação. Modificações ou expansões em subsistemas específicos podem ser realizadas com mínima ou nenhuma alteração na lógica de interface do usuário, ideal para um ambiente dinâmico como o desenvolvimento de jogos e plataformas de recomendação. Essa separação clara entre a interface e os processos de backend assegura que a aplicação permaneça organizada e robusta, facilitando tanto testes quanto manutenções futuras.

## Detalhes da Implementação

### Detalhamento dos Módulos do MyGameHub

- **Cliente** (Interface do Usuário)

**Descrição**: O módulo Cliente no MyGameHub é uma aplicação web desenvolvida com o framework Streamlit, que apresenta uma interface reativa e dinâmica ao usuário. Este módulo é responsável pela apresentação dos dados e pela interação do usuário, incluindo a entrada de dados, visualização de recomendações de jogos, notícias, e interações com o chatbot.
Tecnologia: Utiliza o Streamlit, que permite a rápida construção de interfaces de usuário em Python, com integração direta de elementos de machine learning e processamento de dados.

- **Camada de Lógica** (Serviços de Backend)

**Descrição**: Esta camada encapsula a lógica de negócios do MyGameHub, incluindo a gestão das operações de autenticação, processamento de recomendações de jogos, análise de reviews, e geração de respostas pelo chatbot.

**Submódulos**:
- **Autenticação**: O sistema de autenticação do MyGameHub utiliza o Banco de Dados Postgres para registrar e verificar os usuários. Durante o registro, as informações são criptografadas e armazenadas. No login, o sistema verifica as credenciais e, se corretas, permite o acesso do usuário.

![image](https://github.com/ES2-UFPI/MyGameHub/blob/master/src/images/autenticacao.png)

- **Recomendação de Jogos**: O sistema de recomendação do MyGameHub é um mecanismo inteligente projetado para personalizar as sugestões de jogos para os usuários. O processo começa com o "Input", que é o título do jogo inserido pelo usuário. A partir desse input, a descrição do jogo selecionado é capturada e passa pelo BERT (Bidirectional Encoder Representations from Transformers), um modelo de processamento de linguagem natural que converte o texto em um vetor numérico de 768 dimensões, chamado de "Embedding". Esse embedding é então comparado com uma base pré-computada de embeddings armazenada em formato pickle, representando a descrição de diferentes jogos, usando a métrica de similaridade de cosseno. Esse método avalia a proximidade semântica entre o embedding do input e cada um dos embeddings na base. Os "Top 4 Embeddings" que apresentarem a maior similaridade são selecionados, representando os jogos mais similares ao input do usuário. Finalmente, esses jogos são apresentados ao usuário como recomendações, permitindo-lhes descobrir novos jogos com base em suas preferências e interesses.

![image](https://github.com/ES2-UFPI/MyGameHub/blob/master/src/images/recommendation.png)

- **Análise de Reviews**: A funcionalidade de Análise de Reviews do MyGameHub emprega algoritmos avançados de processamento de linguagem natural para discernir os sentimentos subjacentes nas avaliações postadas pelos usuários. Esta ferramenta sofisticada vasculha as reviews de jogos, examinando nuances e contextos para determinar as percepções e emoções expressas, sejam elas positivas, negativas ou neutras. Com esse entendimento detalhado do sentimento dos usuários, o MyGameHub consegue não apenas aprimorar a precisão das recomendações de jogos, mas também fornecer insights valiosos aos desenvolvedores sobre a recepção de seus jogos, capacitando-os a aperfeiçoar experiências futuras.

![image](https://github.com/ES2-UFPI/MyGameHub/blob/master/src/images/sentiment.png)

- **Chatbot com IA**: O assistente virtual do MyGameHub, construído sobre o framework Langchain, exibe um avançado nível de entendimento contextual através do uso do Retriever-Answer Generator (RAG), que acopla a precisão de um motor de busca baseado em "vectorstore" para rápida recuperação de dados relevantes, com a eloquência de um modelo generativo de linguagem. Isso permite ao chatbot não apenas responder com informações precisas extraídas de um repositório de conhecimento vetorial, mas também engajar em diálogos naturais e contínuos, enriquecendo a interatividade e proporcionando uma experiência de usuário excepcionalmente inteligente e fluida. Ademais, ele possui memória conversacional. 

![image](https://github.com/ES2-UFPI/MyGameHub/blob/master/src/images/RAG2.png)

- **Tecnologias**: Python, bibliotecas de IA como transformers, Langchain e sistemas de análise de sentimentos.

- **Banco de Dados**

**Descrição**: Responsável por armazenar todas as informações críticas do sistema, como dados de usuários, detalhes dos jogos, reviews, e logs de interação com o chatbot.
**Tecnologia**: Utiliza PostgreSQL devido à sua robustez, confiabilidade e suporte a grandes volumes de dados.

- **Conclusão**:
Cada módulo no MyGameHub é projetado para ser altamente coeso e minimamente acoplado aos outros, permitindo que desenvolvimentos, atualizações e manutenção possam ser realizados de forma eficiente e com mínimo impacto nas outras partes do sistema. A escolha de padrões de projeto e tecnologias reflete o compromisso do MyGameHub com a qualidade, a performance e a escalabilidade da plataforma.
