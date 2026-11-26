# 🥖 Padaria.sys — Sistema de Gerenciamento de Pedidos

**Projeto Integrado – DWS | POO | Banco de Dados (BD) – 2026**

<p align="center">
  Sistema web para organizar clientes, funcionários, produtos e pedidos de uma padaria, incluindo endereço de entrega com consulta de CEP.
</p>

---

## 📌 Sobre o projeto

O **Padaria.sys** é um sistema de gerenciamento desenvolvido para facilitar o controle e o registro das atividades de uma padaria. A aplicação reúne cadastros de clientes, funcionários e produtos, além do registro de pedidos e informações de entrega.

O projeto integra as disciplinas de **Desenvolvimento Web (DWS)**, **Programação Orientada a Objetos (POO)** e **Banco de Dados (BD)**, utilizando uma interface web, uma API desenvolvida em Python/Flask e um banco de dados MySQL.

## 🎯 Objetivos

- Organizar os cadastros de clientes, funcionários e produtos.
- Registrar e consultar pedidos.
- Armazenar os itens e quantidades de cada pedido.
- Registrar o endereço de entrega dos pedidos.
- Consultar endereço a partir do CEP por meio da API ViaCEP.
- Integrar front-end, back-end e banco de dados.

## ✨ Funcionalidades

| Área | Funcionalidades |
|---|---|
| 🏠 **Início** | Página principal e atalhos para as áreas do sistema; indicação do status da API. |
| 👥 **Clientes** | Cadastro e consulta de clientes. |
| 👨‍🍳 **Funcionários** | Cadastro e consulta de funcionários e cargos. |
| 🥐 **Produtos** | Cadastro e consulta de produtos, categorias e preços. |
| 🛒 **Pedidos** | Registro e consulta de pedidos, cliente, funcionário, produtos e quantidades. |
| 🚚 **Entrega** | Campos de CEP, rua, número, complemento, bairro, cidade e estado. |
| 📍 **ViaCEP** | Consulta de CEP para preencher automaticamente os dados de endereço disponíveis. |

## 🛠️ Tecnologias

- 🐍 Python
- 🔥 Flask
- 🌍 Flask-CORS
- 🗄️ MySQL
- 💾 SQL
- 🌐 HTML5
- 🎨 CSS3
- ⚡ JavaScript
- 🖥️ XAMPP
- 🐙 Git e GitHub
- 📊 brModelo
- 📍 API ViaCEP

## 📁 Estrutura do projeto

```text
Padaria_do_dudu/
│
├── index.html
├── README.md
│
├── backend/
│   ├── app.py
│   ├── conexao.py
│   ├── testar_conexao.py
│   ├── requirements.txt
│   │
│   ├── daos/
│   │   ├── __init__.py
│   │   └── dao.py
│   │
│   └── models/
│       ├── __init__.py
│       └── entidades.py
│
├── database/
│   ├── banco_padaria.sql
│   └── atualizar_entrega.sql
│
├── docs/
│   ├── conceitual.PNG
│   ├── Logico.png
│   ├── wireframe_inicio.png
│   ├── wireframe_clientes.png
│   ├── wireframe_produtos.png
│   ├── wireframe_funcionarios.png
│   └── wireframe_pedidos.png
│
├── pages/
│   ├── clientes.html
│   ├── funcionarios.html
│   ├── pedidos.html
│   └── produtos.html
│
├── script/
│   └── script.js
│
└── style/
    └── style.css
```

## 🖼️ Documentação visual — diagramas e wireframes

A pasta `docs/` reúne a modelagem do banco de dados e os wireframes das interfaces do sistema.

### Diagramas

- **conceitual.PNG:** representação conceitual do banco de dados.
- **Logico.png:** representação lógica das tabelas e seus relacionamentos.

### Wireframes

| Arquivo | Interface representada |
|---|---|
| `wireframe_inicio.png` | Página inicial e atalhos de gerenciamento. |
| `wireframe_clientes.png` | Cadastro e listagem de clientes. |
| `wireframe_produtos.png` | Cadastro e listagem de produtos. |
| `wireframe_funcionarios.png` | Cadastro e listagem de funcionários. |
| `wireframe_pedidos.png` | Registro de pedidos e área de entrega. |

<sub>Os wireframes são representações visuais de referência das páginas do sistema.</sub>

## 🗄️ Banco de dados

O sistema utiliza o MySQL e o banco de dados **`sistema_padaria`**.

| Tabela | Finalidade |
|---|---|
| `clientes` | Dados dos clientes cadastrados. |
| `funcionarios` | Dados dos funcionários, cargos e situação. |
| `produtos` | Nome, categoria, preço e disponibilidade dos produtos. |
| `pedidos` | Registro dos pedidos, cliente, funcionário, status e endereço de entrega. |
| `itens_pedido` | Produtos, quantidades e preços unitários associados a cada pedido. |

### 📦 Importar o banco no XAMPP

1. Instale e abra o **XAMPP**.
2. Inicie o serviço **MySQL** (e o Apache, se for acessar o phpMyAdmin localmente).
3. Acesse `http://localhost/phpmyadmin`.
4. Clique em **Importar**.
5. Selecione `database/banco_padaria.sql`.
6. Execute a importação. O script cria o banco `sistema_padaria`, as tabelas e alguns registros iniciais.

> **Se o banco já foi criado anteriormente:** use `database/atualizar_entrega.sql` para adicionar os campos de entrega, em vez de importar novamente o banco completo. Confira o script antes de executá-lo para evitar duplicar ou conflitar com alterações já feitas.

## 🐍 Back-end e POO

O back-end foi desenvolvido em Python utilizando Flask para disponibilizar as rotas da API. As classes de entidades estão organizadas em `backend/models/entidades.py`, e as operações de acesso ao banco ficam em `backend/daos/dao.py`.

Os arquivos `__init__.py` dos diretórios `models` e `daos` importam e disponibilizam as classes desses pacotes, facilitando as importações no aplicativo.

### 📦 Instalar dependências

No terminal, entre na pasta `backend`:

```bash
cd backend
pip install -r requirements.txt
```

### 🔎 Testar a conexão

Com o MySQL iniciado e a configuração em `backend/conexao.py` ajustada, execute na pasta `backend`:

```bash
python testar_conexao.py
```

### ▶️ Iniciar a API

Na pasta `backend`, execute:

```bash
python app.py
```

A API estará disponível localmente em:

`http://127.0.0.1:5000`

## 🌐 Executar o front-end

1. Coloque a pasta do projeto em `C:\xampp\htdocs\Padaria_do_dudu`.
2. Inicie o Apache e o MySQL no XAMPP.
3. Execute a API Flask, seguindo as instruções acima.
4. Acesse no navegador:

   `http://localhost/Padaria_do_dudu/`

A página inicial é `index.html`. A navegação para clientes, produtos, funcionários e pedidos é feita pelas páginas localizadas na pasta `pages/`.

## 🔌 Rotas da API

| Método | Rota | Descrição |
|:---:|---|---|
| `GET` | `/` | Status da API e lista de rotas. |
| `GET` | `/api/clientes` | Lista clientes cadastrados. |
| `POST` | `/api/clientes` | Cadastra um cliente. |
| `GET` | `/api/funcionarios` | Lista funcionários. |
| `POST` | `/api/funcionarios` | Cadastra um funcionário. |
| `GET` | `/api/produtos` | Lista produtos. |
| `POST` | `/api/produtos` | Cadastra um produto. |
| `GET` | `/api/pedidos` | Lista pedidos. |
| `POST` | `/api/pedidos` | Registra um pedido com itens e dados de entrega enviados. |

## 📍 Consulta de CEP — ViaCEP

Na página de pedidos, a área de entrega permite informar o CEP e consultar a ViaCEP. Quando o CEP é válido e a API retorna os dados, os campos disponíveis do endereço (logradouro, bairro, cidade e estado) são preenchidos. O número e o complemento são informados manualmente.

A consulta depende de conexão com a internet e da disponibilidade do serviço ViaCEP. O CEP não substitui a conferência do endereço pelo usuário.

## 📚 Etapas do projeto

| Etapa | Entrega |
|---|---|
| 📝 **Modelagem** | Modelagem do banco e diagramas conceitual e lógico. |
| 💻 **Desenvolvimento** | Implementação das entidades, DAOs, conexão e API Flask. |
| 🌐 **Interface** | Páginas HTML, CSS e JavaScript integradas à API. |
| 🚀 **Integração** | Comunicação entre front-end, back-end e MySQL, incluindo registro de pedidos e entrega. |

## 👨‍💻 Projeto Integrado

**Instituição:** Colégio UNASP-HT  
**Turma:** 2° TIA  
**Ano:** 2026  
**Disciplinas:** Desenvolvimento Web (DWS), Programação Orientada a Objetos (POO) e Banco de Dados (BD)

---

<p align="center">
  🥖 <strong>Padaria.sys — Sistema de Gerenciamento de Pedidos</strong><br>
  <i>Projeto Integrado — 2026</i>
</p>