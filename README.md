# 📊 Data Flow --- Sistema de Gerenciamento de Dados (SGBD Desktop)

Data Flow é um sistema completo de gerenciamento de dados desenvolvido
em **Python + Tkinter**, projetado para ser simples, visual, modular e
totalmente offline.\
Ele permite cadastrar, editar, pesquisar e excluir informações em
diversas categorias --- além de gerar relatórios em PDF, visualizar
dados em gráficos e manter todo o histórico de operações através de
auditoria.

------------------------------------------------------------------------

## 🚀 Funcionalidades Principais

-   Interface gráfica moderna e responsiva\
-   CRUD completo (Criar, Ler, Atualizar, Excluir)\
-   Geração de relatórios em PDF\
-   Visualização de dados em gráficos\
-   Sistema de auditoria detalhado (registro de ações, restauração e
    exclusões)\
-   Módulos independentes por categoria (filmes/séries, livros,
    produtos, etc.)\
-   Banco de dados SQLite embutido\
-   Lobby central para navegação\
-   Totalmente offline\
-   Login, cadastro e recuperação de senha

------------------------------------------------------------------------

## ⭐ Tecnologias Utilizadas

-   Python 3.x\
-   Tkinter\
-   Pillow\
-   SQLite\
-   ReportLab\
-   Matplotlib

------------------------------------------------------------------------

## ⚙️ Como Instalar e Rodar

### 1️⃣ Baixe o projeto

Extraia a pasta:

    Data Flow SGBD/

### 2️⃣ Instale o Python

https://www.python.org/downloads/\
Selecione "Add Python to PATH".

### 3️⃣ Instale as dependências

``` bash
pip install pillow reportlab matplotlib
```

### 4️⃣ Abra na IDE

Localize:

    Data Flow SGBD/main.py

### 5️⃣ Execute

``` bash
python main.py
```

------------------------------------------------------------------------

## 📂 Estrutura do Projeto

    Data Flow SGBD/
    ├── main.py
    ├── Lobby.py
    ├── Auditoria.py
    │
    ├── backend.py
    ├── backendseries.py
    ├── backendfilmeseseries.py
    ├── backendfuncionarios.py
    ├── backendjogos.py
    ├── backendlivros.py
    ├── backendmusicas.py
    ├── backendprodutos.py
    ├── backendreceitas.py
    ├── backendveiculos.py
    │
    ├── tela_series.py
    ├── tela_filmeseseries.py
    ├── tela_funcionarios.py
    ├── tela_jogos.py
    ├── tela_livros.py
    ├── tela_musicas.py
    ├── tela_produtos.py
    ├── tela_receitas.py
    ├── tela_veiculos.py
    │
    ├── dados.db
    │
    └── imagens/

------------------------------------------------------------------------

## 📝 Observações

-   Não edite manualmente `dados.db`.\
-   A pasta `imagens/` é essencial.\
-   Cada módulo possui backend próprio.\
-   Auditoria registra tudo e permite restauração.

------------------------------------------------------------------------

## 🤝 Contribuições

Contribuições são bem-vindas!

------------------------------------------------------------------------

## 🧑‍💻 Autor

**Rodrigo Ferreira da Silva Filho**\
📧 contato.rodrigo.tech@gmail.com\
🔗 https://www.linkedin.com/in/rodrigo-ferreira-325527272/
