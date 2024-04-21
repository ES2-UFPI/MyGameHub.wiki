# Diagrama de Implantação do MyGameHub

![Diagram de implantação](https://github.com/ES2-UFPI/MyGameHub/blob/master/src/images/Diagrama%20de%20Implanta%C3%A7%C3%A3o.png)

- **Cliente** (Dispositivo do Usuário):
Aplicação Web Streamlit: Serve como a interface do usuário, construída com Streamlit e acessível via navegadores web ou mobile. Os usuários interagem com o MyGameHub para explorar jogos, ler reviews e conversar com o chatbot. A comunicação com o servidor é realizada através de HTTPS para assegurar a segurança dos dados.

- **Servidor de Aplicação** (Streamlit Sharing):
Streamlit App Server: Hospeda o aplicativo Streamlit e executa a lógica do backend, tratando de funcionalidades como autenticação, recomendação de jogos via BERT, análise de sentimentos das reviews e interações com o chatbot IA, suportado pelo framework Langchain. O Langsmith, integrado ao Langchain, fornece monitoramento avançado e análise de performance para as interações do chatbot. A comunicação com o banco de dados é efetuada via TCP/IP, e o servidor fornece uma REST API para processamento de backend complexo.

- **Banco de Dados** (Servidor de Banco de Dados):
PostgreSQL: Um banco de dados relacional robusto que armazena dados cruciais do usuário, reviews de jogos, e informações de recomendação. Está fisicamente isolado do servidor de aplicação e protegido dentro de uma rede segura, garantindo a integridade e segurança dos dados.
Este diagrama ilustra uma arquitetura em três camadas, cada uma isolada e independente, permitindo atualizações e manutenção sem interrupções transversais. A estrutura promove a estabilidade, a escalabilidade e a segurança, essenciais para uma operação ininterrupta e eficiente do MyGameHub.

Este diagrama ilustra uma arquitetura em três camadas, cada uma isolada e independente, permitindo atualizações e manutenção sem interrupções transversais. A estrutura promove a estabilidade, a escalabilidade e a segurança, essenciais para uma operação ininterrupta e eficiente do MyGameHub.