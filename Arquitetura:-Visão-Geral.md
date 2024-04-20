# Visão Geral
## Arquitetura em Camadas do _MyGameHub_

![Representação da Arquitetura de camadas](https://github.com/ES2-UFPI/MyGameHub/blob/master/src/images/ArquiteturaDeCamadas.png)

> O sistema _MyGameHub_ segue um padrão arquitetural em camadas. No caso do _MyGameHub_, três camadas principais foram adotadas: Visualização, Lógica e Dados.

### Camada de Visualização:
Esta camada é construída utilizando o **Streamlit** e representa a interface com a qual os usuários do _MyGameHub_ interagem. Ela é responsável por:
* Exibir informações sobre jogos, reviews e recomendações de forma clara e intuitiva.
* Receber ações do usuário, como pedidos de recomendação ou submissão de reviews.
* Atualizar a interface de usuário com base nas operações realizadas e nos dados recebidos das outras camadas.

### Camada de Lógica:
A lógica de aplicação do _MyGameHub_ contém a lógica de negócios e as regras de aplicação, que incluem:
* Serviço de Recomendação de Jogos: Utiliza modelos de IA, como **BERT**, para análise de similaridade entre as descrições dos jogos e gerar recomendações personalizadas.
* Serviço de Análise de Reviews: Realiza a análise de sentimentos das reviews submetidas pelos usuários para identificar tendências e opiniões gerais sobre os jogos.
* Serviço de Chatbot para Perguntas sobre Jogos: Gerencia a interação do usuário com um chatbot baseado em IA generativa, desenvolvido com o framework *LangChain*, capaz de responder a perguntas relacionadas a jogos, fornecer assistência e engajar os usuários de maneira interativa.
* Serviço de Journal: Conecta-se com APIs de jogos para coletar as últimas notícias e atualizações, trazendo conteúdo relevante para os usuários.

### Camada de Dados:
Esta camada gerencia a persistência e recuperação de dados, e inclui:
* Interagir com o banco de dados **PostgreSQL** para armazenar informações e dados relevantes do usuário.
* Ler e atualizar as informações conforme as requisições aprovadas pela camada de Lógica.

### Fluxo de Comunicação:
A comunicação entre as camadas segue as direções indicadas no diagrama original, garantindo que:
* A camada de Visualização não interage diretamente com a Camada de Dados, protegendo a integridade e a lógica de negócios da aplicação.
* A Camada de Lógica atua como um intermediário, validando as ações do usuário antes de elas afetarem a Camada de Dados.

### Exemplo de Operação:
Quando um usuário submete uma review de um jogo, a Camada de Visualização captura a ação e encaminha os dados para a Camada de Lógica. Essa camada processa a review com um modelo de análise de sentimentos e, se validada, as informações são armazenadas pela Camada de Dados. O sucesso da operação é então reportado de volta à Visualização, informando o usuário. Um processo similar se desenrola com o sistema de recomendação; a Visualização coleta o título do jogo favorito do usuário e o encaminha para a Lógica, onde descrições são convertidas em vetores pelo modelo **BERT** para calcular similaridades e identificar jogos afins. Os resultados são então apresentados ao usuário pela Visualização. Já o chatbot com IA Generativa, ao receber perguntas na Visualização, as passa para a Lógica, que processa e retorna respostas contextualizadas e relevantes, facilitando uma interação natural e informativa com o usuário.