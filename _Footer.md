<!DOCTYPE html>
<html lang="km">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini Game Bank (Virtual Points)</title>
<style>
  body { font-family: Arial, sans-serif; text-align:center; padding:20px; background:#f0f0f0;}
  .bank { background:#4CAF50; color:white; padding:20px; border-radius:10px; max-width:400px; margin:auto;}
  input { padding:10px; margin:5px; width:80px;}
  button { padding:10px 20px; margin:5px; cursor:pointer;}
  #message { margin-top:10px; }
</style>
</head>
<body>

<h1>Mini Game Bank (Virtual Points)</h1>
<div class="bank">
  <h2>Balance: <span id="balance">1000</span> coins</h2>
  <div>
    Deposit: <input type="number" id="depositAmount" value="0">
    <button onclick="deposit()">Deposit</button>
  </div>
  <div>
    Withdraw: <input type="number" id="withdrawAmount" value="0">
    <button onclick="withdraw()">Withdraw</button>
  </div>
  <p id="message"></p>
</div>

<script>
let balance = 1000;

function deposit() {
  const amount = parseInt(document.getElementById('depositAmount').value);
  if(amount > 0){
    balance += amount;
    updateBalance();
    showMessage(`បានដាក់ ${amount} coins! ✅`, 'green');
  } else showMessage('សូមបញ្ចូលចំនួនត្រឹមត្រូវ ❌', 'red');
}

function withdraw() {
  const amount = parseInt(document.getElementById('withdrawAmount').value);
  if(amount > 0 && amount <= balance){
    balance -= amount;
    updateBalance();
    showMessage(`បានដក ${amount} coins! ✅`, 'green');
  } else showMessage('ចំនួនមិនត្រឹមត្រូវ ❌', 'red');
}

function updateBalance() {
  document.getElementById('balance').textContent = balance;
}

function showMessage(msg, color){
  const m = document.getElementById('message');
  m.textContent = msg;
  m.style.color = color;
}
</script>

</body>
</html>