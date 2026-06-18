# 📋 Sistema de Gerenciamento de Chamados

Uma aplicação web desenvolvida para gerenciar chamados de suporte, permitindo o cadastro de usuários, criação de tickets, acompanhamento de solicitações e gerenciamento administrativo.

## 🚀 Funcionalidades

### 👤 Usuários
- Cadastro de usuários
- Login e autenticação
- Atualização de perfil
- Controle de permissões

### 🎫 Chamados
- Criar chamados
- Visualizar chamados
- Editar chamados
- Alterar status dos chamados
- Definir prioridade
- Excluir chamados

### 📷 Upload de Arquivos
- Envio de imagens para os chamados
- Visualização de anexos
- Armazenamento de evidências

### 🔒 Segurança
- Autenticação via Token/JWT
- Controle de acesso baseado em permissões
- Proteção de rotas

---

## 🏗️ Arquitetura do Projeto

### Backend
- Python
- FastAPI
- SQLAlchemy
- Uvicorn
- PostgreSQL

### Frontend
- HTML5
- CSS3
- JavaScript

### Infraestrutura
- Docker
- Terraform
- Ansible
- Linux Ubuntu Server

---

## 📂 Estrutura do Projeto

```text
projeto/
├── backend/
│   ├── app/
│   │   ├── routes/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── database/
│   │   └── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── chamados.html
│   ├── admin.html
│   ├── css/
│   └── js/
│
├── docker/
├── ansible/
├── terraform/
└── README.md