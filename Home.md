<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Entrega Rápida - Solicite Agora</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: #f4f4f4;
      color: #333;
    }

    header {
      background-color: #007bff;
      color: white;
      padding: 20px;
      text-align: center;
    }

    nav a {
      color: white;
      margin: 0 10px;
      text-decoration: none;
      font-weight: bold;
    }

    .container {
      max-width: 800px;
      margin: 40px auto;
      background-color: white;
      padding: 30px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }

    h2 {
      margin-bottom: 20px;
      color: #007bff;
    }

    form label {
      display: block;
      margin-top: 20px;
      font-weight: bold;
    }

    form input, form select, form textarea {
      width: 100%;
      padding: 12px;
      margin-top: 5px;
      border: 1px solid #ccc;
      border-radius: 4px;
    }

    form button {
      background-color: #25d366;
      color: white;
      padding: 12px 20px;
      border: none;
      border-radius: 4px;
      margin-top: 20px;
      cursor: pointer;
      font-size: 16px;
      width: 100%;
    }

    form button:hover {
      background-color: #1ebe5d;
    }

    footer {
      text-align: center;
      padding: 20px;
      background-color: #ddd;
      margin-top: 40px;
    }

    @media (max-width: 600px) {
      .container {
        margin: 20px;
        padding: 20px;
      }

      header h1 {
        font-size: 24px;
      }

      nav a {
        display: block;
        margin: 10px 0;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>Willian Entregas Rápidas</h1>
    <nav>
      <a href="#">Início</a>
      <a href="#">Serviços</a>
      <a href="#">Contato</a>
    </nav>
  </header>

  <div class="container">
    <h2>Solicite uma Entrega</h2>
    <form id="entregaForm">
      <label for="nome">Seu nome</label>
      <input type="text" id="nome" name="nome" required>

      <label for="telefone">Telefone para contato</label>
      <input type="tel" id="telefone" name="telefone" required>

      <label for="endereco">Endereço de retirada</label>
      <input type="text" id="endereco" name="endereco" required>

      <label for="destino">Endereço de entrega</label>
      <input type="text" id="destino" name="destino" required>

      <label for="descricao">Descrição do item</label>
      <textarea id="descricao" name="descricao" rows="3" required></textarea>

      <label for="tipo">Tipo de entrega</label>
      <select id="tipo" name="tipo">
        <option value="Normal (até 24h)">Normal (até 24h)</option>
        <option value="Expressa (até 2h)">Expressa (até 2h)</option>
      </select>

      <button type="button" onclick="enviarParaWhatsApp()">Enviar pelo WhatsApp</button>
    </form>
  </div>

  <footer>
    &copy; 2025 Entrega Rápida - Todos os direitos reservados.
  </footer>

  <script>
    function enviarParaWhatsApp() {
      const nome = document.getElementById('nome').value;
      const telefone = document.getElementById('telefone').value;
      const endereco = document.getElementById('endereco').value;
      const destino = document.getElementById('destino').value;
      const descricao = document.getElementById('descricao').value;
      const tipo = document.getElementById('tipo').value;

      const mensagem = `📦 *Novo Pedido de Entrega*:
👤 Nome: ${nome}
📞 Telefone: ${telefone}
📍 Retirada: ${endereco}
📦 Destino: ${destino}
📝 Item: ${descricao}
🚚 Tipo de entrega: ${tipo}`;

      const numeroWhatsApp = "5547996167643"; // <- Substitua pelo número da sua empresa
      const url = `https://wa.me/${numeroWhatsApp}?text=${encodeURIComponent(mensagem)}`;
      window.open(url, '_blank');
    }
  </script>

</body>
</html>
