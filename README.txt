# ShoeStore - Backend (Node.js + MySQL)

## Como usar
1. Instale o Node.js e MySQL.
2. Crie o banco de dados executando no MySQL:

   CREATE DATABASE shoestore;
   USE shoestore;
   CREATE TABLE produtos (
     id INT AUTO_INCREMENT PRIMARY KEY,
     nome VARCHAR(100),
     descricao TEXT,
     preco DECIMAL(10,2),
     imagem VARCHAR(255),
     estoque INT,
     categoria VARCHAR(50)
   );

3. Configure o arquivo .env com seus dados do MySQL.
4. No terminal, execute:
   npm install
5. Inicie o servidor com:
   npm run dev
6. Acesse: http://localhost:3000/produtos
