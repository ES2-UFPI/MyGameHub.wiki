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

## Padrões de Projeto
O padrão Facade é empregado para abstrair a complexidade envolvida nas requisições à API de notícias, fornecendo uma interface simplificada em detrimento do uso direto das bibliotecas de requisições HTTP. Este padrão encapsula a lógica de várias chamadas de API em uma única classe, oferecendo uma interface coesa e simplificada para o acesso às funcionalidades providas pela API.

Adicionalmente, o padrão Singleton é utilizado para controlar a conexão com a API de notícias. Com este padrão, assegura-se que uma única instância do objeto de conexão seja criada e reutilizada por toda a aplicação, estabelecendo um ponto de acesso único para todas as operações de requisição. Tal abordagem não só melhora a performance, prevenindo a criação desnecessária de múltiplas instâncias, mas também facilita o gerenciamento de estados e configurações compartilhadas.

A seleção desses padrões de design foi baseada em uma análise criteriosa das exigências particulares do projeto. A integração do Facade promove uma utilização mais clara e direta das capacidades da API de notícias, enquanto que o Singleton garante uma maior consistência nas interações com a referida API. Em conjunto, ambos contribuem significativamente para um código mais estruturado, organizado e eficaz, conforme as diretrizes de boas práticas no desenvolvimento de software.

## Detalhes da Implementação
### Diagrama Geral

![image](https://github.com/ES2-UFPI/MyGameHub/assets/116290320/cbb86568-ac4b-4038-86ee-71abd1d05128)

Conforme explicado na página da Visão Geral, a aplicação é dividida em duas camadas principais: Camada de Visualização e Camada da Lógica. No diagrama acima a Camada da Lógica encontra-se na parte inferior e na parte superior se encontra a Camada de Visualização.

### Diagrama da Camada Lógica
![image](https://github.com/ES2-UFPI/MyGameHub/assets/116290320/4f510b1e-c7d3-40e8-82da-bd4bf23b03c2)

A camada lógica é composta por cinco unidades: UserLogic, GameLogic, AssistantLogic, NewsLogic e ReviewLogic. Cada uma delas implementa todas as funções associadas aos casos de uso que se encontram dentro de sua instância. UserLogic implementa funcionalidades relacionadas ao usuário e a criação/exibição de seu perfil. GameLogic está relacionada aos jogos que são cobertos pela plataforma, que são disponíveis para serem avaliados, avaliação essa que por sua vez é instanciada pela classe ReviewLogic. Por fim a AssistantLogic refletem operações típicas de um chatbot de assistência, que se propõe a conversar e interagir com um usuário.

### Diagrama da Camada de Visualização
A camada de visualização possui três componentes principais: Navegação, Contas e Jogos. Ela é implementada por meio do framework Streamlit. Existem também certos componentes que não pertencem a uma parte específica, pois são comuns a todas elas. Os atributos presentes nas classes dos diagramas abaixo representam os props do componentes para que isso se aplica.

### Visualização principal
![image](https://github.com/ES2-UFPI/MyGameHub/assets/116290320/c53c6b4b-c677-4c22-8df2-102183257570)

A barra principal, que fica no topo da página, fornece um meio para o usuário navegar facilmente por todo o site. Por meio dessa barra é possível acessar os principais componentes da aplicação, como a busca, chatbot, aba de notícias e acessar as notificações do sistema.

### Navegação
![image](https://github.com/ES2-UFPI/MyGameHub/assets/116290320/160bd901-fae8-4661-977f-ed33acb8b366)

A parte de Navegação da Visualização conta com 4 componentes principais: HomePage, SearchPage, CategoryPage e RecommendationTab. Todos eles fazem uso do componente GamePreview para exibir as informações principais dos jogos aos usuários.

### Jogos e Contas
![image](https://github.com/ES2-UFPI/MyGameHub/assets/116290320/150a5b21-aa33-4342-9aca-4f70741d281f)


A área esquerda embarca os componentes da parte de Jogos e a área direita, das Contas. A parte de Jogos tem um componente WishListPage, para a página de lista de desejos, um componente Review, que representa a opinião do usuário sobre o jogo, o componente Recommendation, no qual o sistema fornece recomendações de jogos a partir das reviews do usuário GameInfo, que são a descrição daquele jogo.

A parte das Contas possui os componentes ProfilePage (para o perfil do usuário), ReviewHistoryPage (com um componente-filho ReviewItem) e os componentes LogInPage e SignUpPage.
