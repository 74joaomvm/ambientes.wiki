# 🗃️ Base de Dados

O sistema utiliza uma base de dados **SQLite** (`tabacaria.db`) com as seguintes tabelas principais:

---

## Tabelas

### 🧱 fornecedor
- id (PK)
- nome
- telefone
- email
- morada

### 🧱 produto
- id (PK)
- nome
- categoria
- preco
- stock
- fornecedor_id (FK → fornecedor.id)
- ativo (boolean)

### 🧱 funcionario
- id (PK)
- nome
- username
- password_hash
- role

### 🧱 cliente
- id (PK)
- nome
- telefone
- email

### 🧱 venda
- id (PK)
- data_venda
- total
- funcionario_id (FK → funcionario.id)
- cliente_id (FK → cliente.id)

### 🧱 item_venda
- id (PK)
- venda_id (FK → venda.id)
- produto_id (FK → produto.id)
- quantidade
- subtotal

---

## Relacionamentos

- Um **fornecedor** fornece vários **produtos**  
- Um **funcionário** pode fazer várias **vendas**  
- Um **cliente** pode ter várias **vendas**  
- Uma **venda** tem vários **itens de venda**  

