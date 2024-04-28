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
