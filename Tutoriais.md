
***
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

***

# Streamlit

<img src="https://images.ctfassets.net/23aumh6u8s0i/2Qhstbnq6i34wLoPoAjWoq/9f66f58a22870df0d72a3cbaf77ce5b6/streamlit_hero.jpg" width="700" height="400" style="display: block; margin: auto;">
 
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
- **Conexões**:
Deve se usar o `@st.cache_resource` para armazenar em cache as conexões. Esta é a solução mais geral que permite usar quase qualquer conexão de qualquer biblioteca Python. No entanto, o Streamlit também oferece uma maneira conveniente de lidar com algumas das conexões mais populares, como SQL! st.connection cuida do armazenamento em cache para você, para que você possa desfrutar de menos linhas de código. 
```python
conn = st.connection("my_database")
df = conn.query("select * from my_table")
st.dataframe(df)
```

## Video

[Tutorial Streamlit](https://drive.google.com/file/d/1dAw_pRwyLvBLgYNTcHFuPfbVjaDlhzU-/view?usp=sharing)

***

# LangChain

<img src="https://miro.medium.com/v2/resize:fit:1200/1*-PlFCd_VBcALKReO3ZaOEg.png" width="700" height="400" style="display: block; margin: auto;">

**LangChain** é um framework de código aberto para desenvolvimento de aplicativos alimentados por grandes modelos de linguagem (LLMs), como GPT-3 e GPT-4. Nesse sentido, fornece ferramentas e abstrações para melhorar a personalização, a precisão e a relevância das informações que os modelos geram. Por exemplo, os desenvolvedores podem usar componentes do LangChain para criar novas correntes (chains) de prompts ou personalizar modelos existentes. Ele também inclui componentes que permitem que os LLMs acessem novos conjuntos de dados sem necessitar de retreinamento.

## Instalação

Para utilizar o LangChain, os desenvolvedores instalam o framework em Python com o seguinte comando:
```bash
pip install langchain
```

É importante ressaltar que o uso de API’s de LLMs exige uma chave de API, que você pode obter criando uma conta e acessando aqui. No caso da OpenAI, por exemplo, assim que obtiver uma chave, deve-se defini-la como uma variável de ambiente executando:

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

```py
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

prompt = ...

document_chain = create_stuff_documents_chain(llm, prompt)

retriever = vector.as_retriever()
retrieval_chain = create_retrieval_chain(retriever, document_chain)
```

O código acima utiliza o Langchain para implementar um sistema de busca e resposta baseado em RAG (Retrieval Augmented Generation). 

Primeiramente, ele carrega documentos de um website via WebBaseLoader, os divide com RecursiveCharacterTextSplitter, e gera embeddings desses documentos, que são representações vetoriais dos docs, usando OpenAIEmbeddings. Os embeddings são indexados em uma estrutura FAISS para recuperação eficiente conhecida como “vector store”. Utilizando um template de prompt e a cadeia de documentos create_stuff_documents_chain, o sistema configura o recuperador de informações (retriever) a partir do comando vector.as_retriever() para extrair informações relevantes dos documentos indexados. Por fim, cria-se uma nova chain que une a corrente de documentos e o retriever.

## Memory 

No Langchain, a **memória** é uma funcionalidade crucial que permite que os chatbots mantenham o contexto de conversas anteriores para fornecer respostas mais coerentes e contextualizadas. A memória do chatbot armazena as interações passadas, tanto perguntas do usuário quanto respostas da IA, facilitando a construção de um diálogo contínuo e significativo.

1. Inicialização da Memória
Para iniciar a memória que armazenará o histórico das conversas, você pode criar uma classe ou utilizar uma classe pronta do Langchain, como ChatMessageHistory. Esta classe será responsável por manter o registro de todas as mensagens.

```py
from langchain.memory import ChatMessageHistory

chat_history = ChatMessageHistory()
```

2. Adicionando Mensagens à Memória
Cada vez que um usuário interage com o chatbot, a mensagem do usuário e a resposta do bot são adicionadas à memória. Isso ajuda a preservar o contexto da conversa.

```py
chat_history.add_user_message("Qual é a capital da França?")

chat_history.add_ai_message("A capital da França é Paris.")
```

3. Utilizando a Memória para Gerar Respostas
Ao gerar uma resposta, o sistema pode revisar as mensagens anteriores para fornecer uma resposta contextualmente apropriada.

```py
from langchain.llms import OpenAI
from langchain.chains import CompletionChain

llm = OpenAI(api_key="your_api_key")
completion_chain = CompletionChain(llm=llm)

context = " ".join([msg.content for msg in chat_history.messages])
response = completion_chain(f"Baseado na conversa: {context} Qual a maior cidade da França?")
```

4. Acessando e Revisando o Histórico de Conversas
Permitir que usuários ou desenvolvedores revisem o histórico de mensagens pode ser útil para depuração ou melhoria da experiência do usuário.

```py
for message in chat_history.messages:
    if isinstance(message, HumanMessage):
        print(f"Usuário: {message.content}")
    elif isinstance(message, AIMessage):
        print(f"AI: {message.content}")
```

Esses exemplos mostram como a memória pode ser implementada e manipulada em um chatbot para manter um contexto de conversação, essencial para a continuidade e relevância das interações. A memória ajuda a criar uma experiência de usuário mais rica e personalizada, permitindo que o chatbot responda de forma mais inteligente e informada.

## Video

[Tutorial LangChain](https://drive.google.com/file/d/1ljuNmCvGjeaO2TrDmZkEhyaHvWlKUWlB/view?usp=sharing)

***

# LangSmith

<img src="https://docs.smith.langchain.com/img/langsmith-preview.png" width="800" height="400" style="display: block; margin: auto;">

o **LangSmith**, uma ferramenta capaz de monitorar, avaliar e depurar aplicativos com LLMs, incluindo a capacidade de rastrear automaticamente todas as chamadas de modelo para detectar erros, analisar custos e testar o desempenho em diversas configurações de modelo. Essa visibilidade visa a capacitar aplicativos mais robustos e econômicos.

## Instalação

Para utilizar o LangSmith, os desenvolvedores necessitam ter o LangChain instalado:

```bash
pip install langchain
```

É importante ressaltar que o uso da ferramenta exige a configuração do ambiente para a conexão com os serviços de monitoramento do LangSmith:

```bash
LANGCHAIN_TRACING_V2=true
LANGCHAIN_ENDPOINT="https://api.smith.langchain.com"
LANGCHAIN_API_KEY="<your-api-key>"
LANGCHAIN_PROJECT="tutorial_langchain"
```

Por fim, basta criar um projeto no site do LangSmith para visualizar as requisições feitas para a LLM.

## Principais Conceitos e Recursos

- Tracing e Runs: LangSmith utiliza um sistema de rastreamento sofisticado para monitorar e registrar cada operação dentro de uma aplicação LLM, chamadas de "runs". Esses runs podem ser ações individuais como chamar um LLM, formatar prompts ou executar funções, e são cruciais para análise detalhada de desempenho e depuração​​.

- Projetos e Traces: Um projeto no LangSmith é uma coleção de traces, onde um trace é um conjunto de runs relacionados que juntos representam uma operação completa ou solicitação de usuário. Essa estrutura ajuda a organizar e gerenciar os esforços de desenvolvimento em diferentes aspectos de uma aplicação.

- Avaliação e Testes: LangSmith permite que desenvolvedores criem conjuntos de dados a partir de pares de entrada e saída e usem esses conjuntos para testar e avaliar suas aplicações LLM. Isso pode ser feito usando avaliações manuais e métodos assistidos por IA, garantindo que as aplicações atendam aos padrões de qualidade desejados antes da implantação​​.

- Implantação e Monitoramento: Com ferramentas para implantação com um clique, monitoramento em tempo real e observabilidade abrangente, LangSmith permite que desenvolvedores implantem facilmente suas aplicações e as monitorem em produção. Isso inclui o rastreamento de métricas como latência, custo e qualidade, e garantir que a aplicação se comporte conforme o esperado sob várias condições.

## Video

[Tutorial LangSmith](https://drive.google.com/file/d/1nwDs_lTU8yqd7iveDLi5ltq8-iV2CX1X/view?usp=sharing)

***

# PostgreSQL

<img src="https://www.driven.com.br/wp-content/uploads/2023/04/postgres-sql.png" width="800" height="400" style="display: block; margin: auto;">

O PostgreSQL é um sistema de gerenciamento de banco de dados relacional de código aberto e gratuito. Ele é conhecido por sua confiabilidade, robustez e recursos avançados. O PostgreSQL é altamente extensível e suporta uma ampla gama de recursos, incluindo tipos de dados personalizados, funções armazenadas, replicação, particionamento, entre outros. Ele é usado em uma variedade de aplicativos, desde pequenos projetos até grandes sistemas corporativos, devido à sua escalabilidade e desempenho. Além disso, é uma excelente opção para projetos que exigem conformidade com padrões de SQL e ACID (Atomicidade, Consistência, Isolamento e Durabilidade). Para mais informações, o site oficial pode ser acessado: [PostgreSQL.org](https://www.postgresql.org/)

## Instalação

Para o exemplo dado, utilizamos o SO Ubuntu, baseado em Kernel Linux

**1. Atualizar o gerenciador de pacotes:**

Para atualizar, utilizamos o seguinte comando no terminal:
```console
usuariolinux@random-linux:~$ sudo update
```
> Quando queremos instalar ou atualizar programas no linux, sempre devemos primeiro atualizar o gerenciador de pacotes, para sempre obtermos as ultimas versões dos programas.

**2. Instalar o PostgreSQL**

Para instalar o PostgreSQL, o seguinte comando deve ser escrito no terminal:

```console
usuariolinux@random-linux:~$ sudo apt install postgresql postgresql-contrib
```

> Isso garantirá que o PostgreSQL seja instalado, assim como o pacote contrib, que inclui várias extensões e ferramentas úteis.

**3. Verificar instalação**

Podemos verificar se o PostgreSQL está em execução com o comando:
```console
usuariolinux@random-linux:~$ sudo systemctl status postgresql
```
Caso esteja ativo, o OUTPUT se parecerá com isso:
```console
● postgresql.service - PostgreSQL RDBMS
     Loaded: loaded (/lib/systemd/system/postgresql.service; enabled; vendor pr>
     Active: active (exited) since Sun 2024-04-28 20:38:39 -03; 10s ago
    Process: 31923 ExecStart=/bin/true (code=exited, status=0/SUCCESS)
   Main PID: 31923 (code=exited, status=0/SUCCESS)
        CPU: 1ms
```
**4. Iniciar o serviço PostgreSQL:**

```console
usuariolinux@random-linux:~$ sudo systemctl start postgresql
```
E para parar a execução do PostgreSQL
```console
usuariolinux@random-linux:~$ sudo systemctl stop postgresql
```

**5. Acessar PostgreSQL**

Por padrão, o postgre cria um user chamado "postgres" durante a instalação:
```console
usuariolinux@random-linux:~$ sudo -i -u postgres
```
com isso, alteramos o user atual para postgres, então, agora o terminal se parecerá como:
```console
postgres@random-linux:~$ 
```

**6. Acessando console PostgreSQL**
```console
postgres@random-linux:~$ psql
```
agora, o console se parecerá com isso:
```console
psql (14.11 (Ubuntu 14.11-0ubuntu0.22.04.1))
Type "help" for help.

postgres=#
```

## Manipulando o Banco de Dados

**1. Criando tabelas**
```sql
postgres=# 
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100),
    idade INTEGER
);
```
Isso criará a tabela usuários com as colunas id, nome e idade, sendo id uma chave primária autoincrementada

**2. Inserindo dados na tabela**
```sql
postgres=#
INSERT INTO usuarios (nome, idade) VALUES ('João', 30);
INSERT INTO usuarios (nome, idade) VALUES ('Maria', 25);
```
Isso irá inserir 2 usuários: um com nome João e idade 30, e outro com nome Maria e idade 25

**3. Selecionando dados da tabela**
Podemos exibir todas as linhas da tabela usuários com o comando:
```sql
postgres=# 
SELECT * FROM usuarios;
```

E, se todas operações até agora tiverem sido bem executadas, o output será:
```sql
 id | nome  | idade 
----+-------+-------
  1 | João  |    30
  2 | Maria |    25
(2 rows)
```

**4. Apagar tabelas**
Por fim, podemos apagar uma tabela inteira com um comando, o que pode ser perigoso, pois a tabela não poderá ser recuperada:
```sql
postgres=# 
DROP TABLE usuarios;
```

## Video

[Tutorial Postgres](https://drive.google.com/file/d/1UgK6GyqlC9ICNfi2XaIjmaY8VHqsAmGC/view?usp=sharing)

***

# BERT

<img src="https://karmajack.com/wp-content/uploads/2019/12/Google-BERT-What-you-probably-didnt-know-about-the-AI.png" width="700" height="400" style="display: block; margin: auto;">

O BERT (Bidirectional Encoder Representations from Transformers) é um modelo avançado de processamento de linguagem natural desenvolvido pela Google. Ele utiliza a arquitetura dos Transformers e pode ser utilizado para diversos casos práticos, incluindo classificação de sentimentos e a geração de embeddings, por exemplo, que são representações numéricas densas de textos. Essas representações capturam contextos complexos de palavras dentro de frases devido à sua natureza bidirecional, o que permite ao modelo entender melhor o significado do texto. O BERT pode ser pré-treinado em grandes corpora de texto e depois ajustado (fine-tuned) para tarefas específicas, como classificação de texto (determinando se uma frase é spam ou não), análise de sentimentos, entre outras. Neste ajuste, os embeddings gerados pelo BERT são usados como entrada para outro modelo, como um classificador de rede neural tipo MLP (Multi-Layer Perceptron), que aprende a realizar a tarefa específica com base nas características extraídas pelo BERT.


## Instalação e Uso
Para utilizar o BERT, você pode instalar a biblioteca transformers via pip:

`pip install transformers`

Depois de instalar a biblioteca, você pode importar o modelo BERT conforme necessário em seu código Python. Por exemplo, para importar o modelo BERT pré-treinado:

```py
from transformers import BertModel, BertTokenizer

model = BertModel.from_pretrained('bert-base-uncased')
```

## Embeddings
Os embeddings são uma forma de representação numérica de palavras, frases ou outros tipos de dados textuais em um espaço vetorial. Eles capturam as relações semânticas e contextuais entre as palavras, permitindo que modelos de linguagem compreendam e processem melhor o texto. Esses modelos pré-treinados, como o BERT, codificam palavras e sentenças em vetores de alta dimensão, onde propriedades semânticas e relacionamentos entre palavras são capturados de forma a representar melhor o significado do texto.

```py
def generate_embeddings(text):
    tokenizer = BertTokenizer.from_pretrained('bert-base-uncased')
    model = BertModel.from_pretrained('bert-base-uncased')
    inputs = tokenizer(text, return_tensors='pt', max_length=512, truncation=True, padding=True)
    with torch.no_grad():
        outputs = model(**inputs)
    embeddings = outputs.last_hidden_state.mean(dim=1).squeeze()
    return embeddings.numpy()
```
Dessa forma, ao registrar os embeddings de 2 ou mais textos, podemos comparar e definir sua similaridade, por exemplo, calculando a similaridade de cosseno
```py
text = "Felizmente, o sol brilha intensamente sobre a vastidão do oceano azul"
embedding1 = generate_embeddings(text)
text2 = "Felizmente, o sol brilha intensamente sobre a vastidão do oceano cinza"
embedding2 = generate_embeddings(text2)

similarity = cosine_similarity([embedding1], [embedding2])

print("Similaridade de cosseno:", similarity[0][0])
Similaridade de cosseno: 0.99289227
```

## Video

[Tutorial BERT](https://drive.google.com/file/d/1UWKBSM4mSwj2pc3d2AeydHq_4HhNP8sv/view?usp=sharing)
***
