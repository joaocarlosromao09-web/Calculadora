[index.html](https://github.com/user-attachments/files/26513067/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Calculadora</title>
  <style>
    body {
      font-family: Arial;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #222;
    }
    .calc {
      background: #333;
      padding: 20px;
      border-radius: 10px;
    }
    input {
      width: 100%;
      height: 40px;
      margin-bottom: 10px;
      font-size: 18px;
      text-align: right;
    }
    button {
      width: 60px;
      height: 40px;
      margin: 2px;
      font-size: 16px;
    }
  </style>
</head>
<body>

<div class="calc">
  <input type="text" id="display" disabled>

  <div>
    <button onclick="add('7')">7</button>
    <button onclick="add('8')">8</button>
    <button onclick="add('9')">9</button>
    <button onclick="add('/')">/</button>
  </div>

  <div>
    <button onclick="add('4')">4</button>
    <button onclick="add('5')">5</button>
    <button onclick="add('6')">6</button>
    <button onclick="add('*')">*</button>
  </div>

  <div>
    <button onclick="add('1')">1</button>
    <button onclick="add('2')">2</button>
    <button onclick="add('3')">3</button>
    <button onclick="add('-')">-</button>
  </div>

  <div>
    <button onclick="add('0')">0</button>
    <button onclick="clearDisplay()">C</button>
    <button onclick="calculate()">=</button>
    <button onclick="add('+')">+</button>
  </div>
</div>

<script>
  function add(value) {
    document.getElementById("display").value += value;
  }

  function clearDisplay() {
    document.getElementById("display").value = "";
  }

  function calculate() {
    try {
      let result = eval(document.getElementById("display").value);
      document.getElementById("display").value = result;
    } catch {
      alert("Erro");
    }
  }
</script>

</body>
</html>
