<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Loja de Roupas</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f4f4f4;
    }
    header {
      background: #222;
      color: white;
      padding: 1rem;
      text-align: center;
    }
    nav {
      background: #444;
      padding: 0.5rem;
      text-align: center;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
    }
    .container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1rem;
      padding: 1rem;
    }
    .produto {
      background: white;
      padding: 1rem;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      text-align: center;
    }
    .produto img {
      width: 100%;
      height: 250px;
      object-fit: cover;
    }
    .produto button {
      background: #007bff;
      color: white;
      border: none;
      padding: 0.5rem 1rem;
      margin-top: 0.5rem;
      cursor: pointer;
      border-radius: 5px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Loja de Roupas Estilo&Moda</h1>
  </header>
  <nav>
    <a href="#">Início</a>
    <a href="#">Masculino</a>
    <a href="#">Feminino</a>
    <a href="#">Contato</a>
  </nav>
  <main class="container">
    <div class="produto">
      <img src="https://via.placeholder.com/300x250?text=Camiseta+Masculina" alt="Camiseta Masculina">
      <h2>Camiseta Masculina</h2>
      <p>R$ 59,90</p>
      <button>Comprar</button>
    </div>
    <div class="produto">
      <img src="https://via.placeholder.com/300x250?text=Vestido+Feminino" alt="Vestido Feminino">
      <h2>Vestido Feminino</h2>
      <p>R$ 129,90</p>
      <button>Comprar</button>
    </div>
    <div class="produto">
      <img src="https://via.placeholder.com/300x250?text=Jaqueta+Jeans" alt="Jaqueta Jeans">
      <h2>Jaqueta Jeans</h2>
      <p>R$ 199,90</p>
      <button>Comprar</button>
    </div>
    <div class="produto">
      <img src="https://via.placeholder.com/300x250?text=Calça+Jogger" alt="Calça Jogger">
      <h2>Calça Jogger</h2>
      <p>R$ 89,90</p>
      <button>Comprar</button>
    </div>
  </main>
</body>
</html>
