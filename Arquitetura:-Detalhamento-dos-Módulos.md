# Detalhamento dos Módulos
## Camada de Visualização
![image](https://github.com/ES2-UFPI/MyGameHub/assets/116290320/f704c4d5-9b5f-441d-b402-a8ee57c265f7)

A camada de Visualização é dividida em três módulos: Navegação, Contas e Jogos.
Todos esse módulos ficam contidos dentro de uma Visualização Principal, que acompanha o usuário em qualquer instância da aplicação.

O módulo de Navegação é subdividido nas partes Página Inicial, Filtragem e busca, Notificações e Chatbot. Essas partes não necessariamente são separadas umas das outras: elas foram assim divididas porque lidam, cada uma, com conceitos particulares que merecem uma especialização maior. As partes também podem incluir mais de um componente ou página (relacionados entre si). A parte "Filtragem e busca" lida com a navegação pela categoria dos jogos, aplicação de filtros e a busca por um título específico fornecido pelo usuário. As partes de Notificação e Chatbot não constituem páginas completas, mas apenas abas onde o usuário pode ver suas notificações e interagir com outros usuários por meio de mensagens, respectivamente. O módulo de notícias constitui uma página com as notícias mais recentes em relação aos jogos, referentes a lançamentos, anúncios, cenário de e-sports e outras informações relevantes para os fãs de jogos. O módulo de calendário constitui uma página com a data de lançamento dos jogos e promoções vigentes.

O módulo Contas é subdividido nas partes Perfil, Avaliações e Favoritos. A parte de Avaliações é responsável por registrar (em ordem cronológica) as classificações e resenhas do usuário. O Perfil é responsável por exibir informações do usuário e configurações, além dos seus jogos registrados como "Favoritos".

O módulo Jogos é subdividido em Descrição, Lista de Desejos, Reviews e Recomendações. A parte de Descrição exibe informações dos jogos, como gênero, sinopse, preço e requisitos mínimos. A lista de desejos constitui uma página relativa aos jogos que ainda não foram jogados pelo usuário e que são de seu interesse. As Reviews e Recomendações são uma parte que não constituem uma página completa e que contam com as avaliações já feitas do jogo, além das recomendações de outros jogos baseadas nessas avaliações.

Os módulos não se comunicam diretamente entre si, porém partes do mesmo módulo podem interagir umas com as outras sem um intermediário. A comunicação entre módulos diferentes, caso necessário, se dá pelo intermédio da Visualização Principal