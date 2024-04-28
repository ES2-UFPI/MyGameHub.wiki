# Preparação do Ambiente de trabalho 
Para preparar um ambiente de trabalho adequado para a utilização do Python em um projeto, é importante seguir algumas etapas essenciais que garantam a organização, a compatibilidade das bibliotecas e a reprodutibilidade do ambiente por outros desenvolvedores ou em diferentes máquinas. Aqui estão os passos recomendados para configurar um ambiente Python:
## Instalação do Python
Certifique-se de que o Python está instalado no sistema. Você pode baixar o Python do site oficial [python.org](https://www.python.org/downloads/). É recomendável usar a versão mais recente, a menos que na aplicação tenha requisitos específicos que exigem uma versão anterior.
## Configuração do Ambiente Virtual
Um ambiente virtual é uma área isolada do sistema onde se pode instalar pacotes Python sem afetar outros projetos ou o sistema operacional como um todo. Para criar um ambiente virtual, é usado venv (incluído por padrão no Python 3.3 e superior) ou virtualenv (para versões mais antigas). Para criar e ativar um ambiente virtual, siga estes passos:
- Linux/Mac:
```bash
python3 -m venv nome_do_ambiente
source nome_do_ambiente/bin/activate
```
- Windows:
```bash
python -m venv nome_do_ambiente
nome_do_ambiente\Scripts\activate
```
## Gerenciamento de Dependências
Para gerenciar as dependências do projeto, é importante criar um arquivo requirements.txt que lista todas as bibliotecas necessárias. Para gerar este arquivo automaticamente se usa o comando pip freeze > requirements.txt depois de instalar todas as dependências necessárias no ambiente virtual. Para instalar as dependências de um arquivo requirements.txt, use:
```bash
pip install -r requirements.txt
```

# Streamlit 
Para configurar um ambiente detalhado e otimizado para o desenvolvimento de aplicações interativas usando o Streamlit, é importante entender as funcionalidades e a flexibilidade que o Streamlit oferece. Vamos detalhar mais sobre o uso específico do Streamlit em um projeto, incluindo melhores práticas e funcionalidades avançadas.
## Instalação e Configuração do Ambiente
Antes de começar, assegure-se de que seu ambiente Python esteja configurado adequadamente:
- **Python 3.6+**: O Streamlit requer uma versão recente do Python. Se ainda não instalou, você pode obter a versão mais recente em [python.org](https://www.python.org/downloads/).
- **Instalação do Streamlit**:
```bash
pip install streamlit
```
## Desenvolvimento de Aplicações com Streamlit:
Ao desenvolver com Streamlit, você pode utilizar diversas funcionalidades para enriquecer sua aplicação:
- **Componentes Básicos**:
```python
import streamlit as st

st.title('Meu Aplicativo Streamlit')
st.text('Este é um exemplo de texto.')
st.markdown('### Isto é um markdown')
st.button('Clique aqui!')
st.write('Escrevendo dados na tela.')
```
- **Interatividade**:
É possível utilizar widgets para interação do usuário:
```python
slider_val = st.slider('Escolha um valor', 0, 100)
if st.button('Mostrar valor'):
    st.write(f'O valor escolhido é {slider_val}')
```
- **Gráficos e Visualizações**:
O Streamlit suporta várias bibliotecas de visualização:
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.DataFrame(np.random.randn(50, 2), columns=['A', 'B'])
st.line_chart(df)
```
# LangChain

**LangChain** é um framework de código aberto para desenvolvimento de aplicativos alimentados por grandes modelos de linguagem (LLMs), como GPT-3 e GPT-4. Nesse sentido, fornece ferramentas e abstrações para melhorar a personalização, a precisão e a relevância das informações que os modelos geram. Por exemplo, os desenvolvedores podem usar componentes do LangChain para criar novas correntes (chains) de prompts ou personalizar modelos existentes. Ele também inclui componentes que permitem que os LLMs acessem novos conjuntos de dados sem necessitar de retreinamento.

Para utilizar o LangChain, os desenvolvedores instalam o framework em Python com o seguinte comando:
```bash
pip install langchain
```

É importante ressaltar que o uso de API’s de LLMs exige uma chave de API, que você pode obter criando uma conta e acessando aqui. Assim que tiver uma chave,
deve-se defini-la como uma variável de ambiente executando:

```bash
export OPENAI_API_KEY="..."
```
## Chain

Um conceito definitivamente crucial para o desenvolvimento é o de **chains** ou correntes. Elas contém vários componentes de IA no LangChain para fornecer respostas sensíveis ao contexto. Uma corrente é uma série de ações automatizadas desde a consulta do usuário até a saída do modelo. Por exemplo, os desenvolvedores podem usar uma corrente para:

- Estabelecer conexão com diferentes fontes de dados.
- Gerar conteúdo exclusivo.
- Traduzir vários idiomas.
- Responder às perguntas dos usuários. 

As correntes são compostas por elos. Cada ação que os desenvolvedores agrupam para formar uma sequência encadeada é chamada de elo. Com os elos, os desenvolvedores podem dividir tarefas complexas em várias tarefas menores. São exemplos de elos:

- Formatar a entrada do usuário. 
- Enviar uma consulta para um LLM. 
- Recuperar dados do armazenamento em nuvem.
- Traduzir de um idioma para outro.

```
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

llm = ChatOpenAI(api_key="...")

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a world class technical documentation writer."),
    ("user", "{input}")
])

output_parser = StrOutputParser()

chain = prompt | llm | output_parser

chain.invoke({"input": "how can langsmith help with testing?"})
```

O código acima cria uma cadeia de processamento de linguagem utilizando o framework **LangChain**, especificamente configurado para um chatbot que usa o serviço de IA da OpenAI. Ele inicia definindo uma instância do modelo de chat da OpenAI com uma chave de API. Um template de prompt é criado para simular uma conversa onde o sistema se apresenta como um escritor de documentação técnica de classe mundial. Em seguida, um parser de saída é configurado para interpretar a resposta como uma string. O prompt, o modelo de linguagem e o parser são elos combinados em uma cadeia, que é então invocada com uma entrada de usuário para gerar uma resposta sobre como o Langsmith pode ajudar com testes.

## RAG (Retrieval Augmented Generation)

Outro conceito bastante importante é o **RAG**. Essencialmente, o RAG é uma técnica de processamento de linguagem natural que une a capacidade de busca de informações de um "Retriever" com as habilidades de geração de texto de uma LLM. O "Retriever" procura em um grande banco de dados, ou "knowledge base", para encontrar fragmentos de texto relevantes para um determinado prompt ou pergunta; esses fragmentos são conhecidos como "documentos de suporte". Em seguida, modelos de linguagem sofisticados como GPT-3 ou GPT-4, utilizam esses documentos para entender o contexto e gerar uma resposta que não só é relevante e informada pelo conhecimento recuperado, mas também coesa e adaptada ao estilo da interação. Este processo permite que sistemas de IA produzam respostas que refletem um entendimento mais profundo e uma capacidade de resposta mais específica, tendo como base uma vasta quantidade de informações que vão além do treinamento inicial do modelo de linguagem.

```py
from langchain_community.document_loaders import WebBaseLoader
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import FAISS
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain.chains import create_retrieval_chain

loader = WebBaseLoader("https://docs.smith.langchain.com/user_guide")

docs = loader.load()

embeddings = OpenAIEmbeddings()

text_splitter = RecursiveCharacterTextSplitter()
documents = text_splitter.split_documents(docs)
vector = FAISS.from_documents(documents, embeddings)

prompt = ChatPromptTemplate.from_template("""Answer the following question based only on the provided context:

<context>
{context}
</context>

Question: {input}""")

document_chain = create_stuff_documents_chain(llm, prompt)

retriever = vector.as_retriever()
retrieval_chain = create_retrieval_chain(retriever, document_chain)

response = retrieval_chain.invoke({"input": "how can langsmith help with testing?"})
print(response["answer"])
```

O código acima utiliza o Langchain para implementar um sistema de busca e resposta baseado em RAG (Retrieval Augmented Generation). Primeiramente, ele carrega documentos de um website via WebBaseLoader, os divide com RecursiveCharacterTextSplitter, e gera embeddings desses documentos, que são representações vetoriais dos docs, usando OpenAIEmbeddings. Os embeddings são indexados em uma estrutura FAISS para recuperação eficiente conhecida como “vector store”. Utilizando um template de prompt e a cadeia de documentos create_stuff_documents_chain, o sistema configura o vector.as_retriever() para extrair informações relevantes dos documentos indexados. O resultado final é uma resposta gerada, baseada no conteúdo mais relevante encontrado, à pergunta do usuário sobre a utilidade do Langsmith em testes.