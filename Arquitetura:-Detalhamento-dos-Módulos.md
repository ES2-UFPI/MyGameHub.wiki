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
**Descrição**: O módulo Cliente no MyGameHub é uma aplicação web desenvolvida com o framework Streamlit, que apresenta uma interface reativa e dinâmica ao usuário. Este módulo é responsável pela apresentação dos dados e pela interação do usuário, incluindo a entrada de dados, visualização de recomendações de jogos, notícias, e interações com o chatbot.
Tecnologia: Utiliza o Streamlit, que permite a rápida construção de interfaces de usuário em Python, com integração direta de elementos de machine learning e processamento de dados.

- **Camada de Lógica** (Serviços de Backend)
**Descrição**: Esta camada encapsula a lógica de negócios do MyGameHub, incluindo a gestão das operações de autenticação, processamento de recomendações de jogos, análise de reviews, e geração de respostas pelo chatbot.

**Submódulos**:
- **Autenticação**: Simplesmente gerencia o registro e o login dos usuários.

- **Recomendação de Jogos**: O sistema de recomendação do MyGameHub é um mecanismo inteligente projetado para personalizar as sugestões de jogos para os usuários. O processo começa com o "Input", que é o título do jogo inserido pelo usuário. A partir desse input, a descrição do jogo selecionado é capturada e passa pelo BERT (Bidirectional Encoder Representations from Transformers), um modelo de processamento de linguagem natural que converte o texto em um vetor numérico de 768 dimensões, chamado de "Embedding". Esse embedding é então comparado com uma base pré-computada de embeddings armazenada em formato pickle, representando a descrição de diferentes jogos, usando a métrica de similaridade de cosseno. Esse método avalia a proximidade semântica entre o embedding do input e cada um dos embeddings na base. Os "Top 4 Embeddings" que apresentarem a maior similaridade são selecionados, representando os jogos mais similares ao input do usuário. Finalmente, esses jogos são apresentados ao usuário como recomendações, permitindo-lhes descobrir novos jogos com base em suas preferências e interesses.

![image](https://github.com/ES2-UFPI/MyGameHub/blob/master/src/images/recommendation.png)

- **Análise de Reviews**: A funcionalidade de Análise de Reviews do MyGameHub emprega algoritmos avançados de processamento de linguagem natural para discernir os sentimentos subjacentes nas avaliações postadas pelos usuários. Esta ferramenta sofisticada vasculha as reviews de jogos, examinando nuances e contextos para determinar as percepções e emoções expressas, sejam elas positivas, negativas ou neutras. Com esse entendimento detalhado do sentimento dos usuários, o MyGameHub consegue não apenas aprimorar a precisão das recomendações de jogos, mas também fornecer insights valiosos aos desenvolvedores sobre a recepção de seus jogos, capacitando-os a aperfeiçoar experiências futuras.

![image](https://github.com/ES2-UFPI/MyGameHub/blob/master/src/images/sentiment.png)

- **Chatbot com IA**: O assistente virtual do MyGameHub, construído sobre o framework Langchain, exibe um avançado nível de entendimento contextual através do uso do Retriever-Answer Generator (RAG), que acopla a precisão de um motor de busca baseado em "vectorstore" para rápida recuperação de dados relevantes, com a eloquência de um modelo generativo de linguagem. Isso permite ao chatbot não apenas responder com informações precisas extraídas de um repositório de conhecimento vetorial, mas também engajar em diálogos naturais e contínuos, enriquecendo a interatividade e proporcionando uma experiência de usuário excepcionalmente inteligente e fluida. Ademais, ele possui memória conversacional. 

![image](https://github.com/ES2-UFPI/MyGameHub/blob/master/src/images/RAG2.png)

- **Tecnologias**: Python, bibliotecas de IA como transformers, Langchain e sistemas de análise de sentimentos.

- **Banco de Dados**:
**Descrição**: Responsável por armazenar todas as informações críticas do sistema, como dados de usuários, detalhes dos jogos, reviews, e logs de interação com o chatbot.
**Tecnologia**: Utiliza PostgreSQL devido à sua robustez, confiabilidade e suporte a grandes volumes de dados.

- **Conclusão**:
Cada módulo no MyGameHub é projetado para ser altamente coeso e minimamente acoplado aos outros, permitindo que desenvolvimentos, atualizações e manutenção possam ser realizados de forma eficiente e com mínimo impacto nas outras partes do sistema. A escolha de padrões de projeto e tecnologias reflete o compromisso do MyGameHub com a qualidade, a performance e a escalabilidade da plataforma.
