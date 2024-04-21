# Definição Tecnológica do MyGameHub

O **MyGameHub** é um projeto que utiliza **Python** como a linguagem de programação primária, aproveitando sua sintaxe clara e suporte a múltiplas bibliotecas voltadas para desenvolvimento web, processamento de dados, e machine learning.

A interface de usuário é construída com o **Streamlit**, um framework poderoso e eficiente para criar aplicativos web de forma rápida e com menos código. O Streamlit é projetado para aplicações de análise de dados e machine learning em Python, permitindo que os desenvolvedores criem aplicativos interativos com facilidade, porém é uma ferramenta tão poderosa que pode ser facilmente utilizada para qualquer fim.

Para a implementação do sistema de recomendação, o **MyGameHub** utiliza o modelo desenvolvido pela Google **BERT** (Bidirectional Encoder Representations from Transformers) através da biblioteca transformers da Hugging Face, que oferece uma maneira prática de transformar descrições de jogos em embeddings e calcular similaridades.

O componente de chatbot é impulsionado pelo framework **Langchain**, que é uma nova ferramenta especializada em incorporar modelos de linguagem avançados, como o **GPT-4**, para criar experiências de conversação ricas e naturais. Com ele, é possível a criação de sistemas conversacionais robustos que incluem memória conversacional, permitindo que o chatbot acompanhe e faça referência a aspectos de conversas anteriores. Além disso, a integração com a tecnologia de Retriever-Answer Generator (RAG) possibilita que o chatbot busque informações relevantes de um grande conjunto de dados para fornecer respostas informativas e precisas, ampliando a profundidade e relevância das interações.

Ademais, o projeto utiliza o **LangSmith**, uma ferramenta capaz de monitorar, avaliar e depurar aplicativos com LLMs, incluindo a capacidade de rastrear automaticamente todas as chamadas de modelo para detectar erros, analisar custos e testar o desempenho em diversas configurações de modelo. Essa visibilidade visa a capacitar aplicativos mais robustos e econômicos.

Em termos de armazenamento de dados, o **PostgreSQL** foi escolhido por sua robustez e confiabilidade como sistema de banco de dados relacional. A interação com o banco de dados é mediada pelo **SQLAlchemy**, um ORM e toolkit SQL que proporciona uma interface eficiente para o PostgreSQL.

O gerenciamento de estado é tratado no backend, com recursos oferecidos pelo Streamlit. A ferramenta também permite o uso de recursos de **caching** para otimizar o processamento de dados, mantendo os dados e informações entre as execuções do aplicativo.

Para deployment e hospedagem, o MyGameHub tira vantagem da hospedagem própria do Streamlit, o **Streamlit Sharing**, que permite aos desenvolvedores compartilhar rapidamente seus aplicativos web construídos com Streamlit. Isso facilita a implantação contínua e o compartilhamento de protótipos e produtos finais.

A qualidade do código é assegurada por ferramentas como **Flake8** e **Black**, que ajudam a manter o código limpo e alinhado com as melhores práticas de codificação em Python.

O **Streamlit Sharing** oferece uma solução integrada para deployment, reduzindo a complexidade e acelerando o processo de levar a aplicação do ambiente de desenvolvimento para a produção, simplificando a publicação de atualizações e facilitando o acesso dos usuários ao MyGameHub.

<img align="center" alt="html5" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img align="center" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white" />
<img align="center" alt="html5" src="https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white"/>
<img align="center" alt="html5" src="https://img.shields.io/badge/chatGPT-74aa9c?style=for-the-badge&logo=openai&logoColor=white"/>
<img align="center" alt="html5" src="https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white"/>
<img align="center" alt="html5" src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white"/>