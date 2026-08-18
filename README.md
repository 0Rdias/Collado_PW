# Sistema de Gerenciamento de Conteúdo - AMS Laravel

Projeto desenvolvido para demonstração prática de **Migrations**, **Relacionamentos e Cardinalidades** e **Foreign Keys** no Laravel usando banco de dados MySQL local.

---

## 📊 Estrutura e Diagrama do Banco de Dados

### Diagrama Entidade-Relacionamento (ERD) Textual

```text
+---------------+         1 : 1         +---------------+
|     users     | --------------------> |   profiles    |
+---------------+                       +---------------+
| id (PK)       |                       | id (PK)       |
| name          |                       | user_id (FK,U)|
| email         |                       | bio           |
+---------------+                       +---------------+
        |
        | 1 : N
        v
+---------------+         1 : N         +---------------+         N : 1         +---------------+
|     posts     | --------------------> |   post_tag    | <-------------------- |     tags      |
+---------------+                       +---------------+                       +---------------+
| id (PK)       |                       | id (PK)       |                       | id (PK)       |
| user_id (FK)  |                       | post_id (FK)  |                       | name          |
| title         |                       | tag_id (FK)   |                       +---------------+
| content       |                       +---------------+
+---------------+
```

---

## 📋 Explicação das Tabelas e Relacionamentos

### 1. Relacionamento 1:1 (Um para Um)
* **Tabelas:** `users` ↔ `profiles`
* **Explicação:** Cada usuário possui apenas um perfil associado, e cada perfil pertence a um único usuário.
* **Implementação:** A tabela `profiles` possui a chave estrangeira `user_id` com restrição de unicidade (`UNIQUE`), garantindo que não existam múltiplos perfis para o mesmo usuário.

---

### 2. Relacionamento 1:N (Um para Muitos)
* **Tabelas:** `users` ↔ `posts`
* **Explicação:** Um usuário pode criar múltiplos posts, mas cada post pertence exclusivamente a um único usuário.
* **Implementação:** A tabela `posts` possui a chave estrangeira `user_id` apontando para a chave primária `id` da tabela `users`.

---

### 3. Relacionamento N:M (Muitos para Muitos)
* **Tabelas:** `posts` ↔ `tags` (através da tabela pivô `post_tag`)
* **Explicação:** Um post pode possuir várias tags (ex: *Laravel*, *PHP*, *MySQL*), e uma tag pode estar vinculada a vários posts diferentes.
* **Implementação:** A tabela pivô `post_tag` gerencia esse vínculo contendo as chaves estrangeiras `post_id` e `tag_id`, com exclusão em cascata (`ON DELETE CASCADE`).

---

## 🚀 Como Executar o Projeto

1. Configure as credenciais do MySQL no arquivo `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=ams_laravel_db
   DB_USERNAME=root
   DB_PASSWORD=
   ```

2. Execute as migrations para criar a estrutura no banco de dados:
   ```bash
   php artisan migrate
   ```
