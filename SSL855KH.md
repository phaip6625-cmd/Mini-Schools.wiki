# <!DOCTYPE html>
<html lang="km">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini Game Bank - Virtual Coins</title>
<style>
body { font-family: Arial, sans-serif; text-align:center; background:#f0f0f0; padding:20px;}
h1,h2,h3 { color:#4CAF50; }
.container { max-width:500px; margin:auto; background:white; padding:20px; border-radius:10px; box-shadow:0 0 10px rgba(0,0,0,0.2);}
input { padding:10px; margin:5px; width:80%; }
button { padding:10px 20px; margin:5px; cursor:pointer; }
#message { margin-top:10px; color:red; }
.leaderboard { text-align:left; margin-top:20px; }
</style>
</head>
<body>

<h1>Mini Game Bank 🎮</h1>

<div class="container" id="auth">
  <h2>Login / Register</h2>
  <input type="text" id="username" placeholder="ឈ្មោះអ្នកលេង"><br>
  <button onclick="login()">ចូល / បង្កើតថ្មី</button>
  <p id="authMessage"></p>
</div>

<div class="container" id="game" style="display:none;">
  <h2>ស្វាគមន៍, <span id="playerName"></span>!</h2>
  <h3>Balance: <span id="balance">100</span> coins</h3>

  <h3>Deposit Coins</h3>
  <input type="number" id="depositAmount" placeholder="ចំនួន"><br>
  <button onclick="deposit()">Deposit</button>

  <h3>Withdraw Coins</h3>
  <input type="number" id="withdrawAmount" placeholder="ចំនួន"><br>
  <button onclick="withdraw()">Withdraw</button>

  <h3>Play Game</h3>
  <p>Click play → 50% chance to win 10 coins, lose 5 coins if fail</p>
  <button onclick="playGame()">Play 🎲</button>

  <p id="message"></p>

  <h3>Leaderboard</h3>
  <div class="leaderboard" id="leaderboard"></div>
</div>

<script>
let player = null;
let balance = 100;
let leaderboard = JSON.parse(localStorage.getItem('leaderboard')) || [];

function login(){
  const name = document.getElementById('username').value.trim();
  const authMsg = document.getElementById('authMessage');
  if(name === ''){ authMsg.textContent = "សូមបញ្ចូលឈ្មោះអ្នកលេង"; return; }
  player = name;
  let saved = JSON.parse(localStorage.getItem(player));
  if(saved) balance = saved.balance;
  document.getElementById('playerName').textContent = player;
  document.getElementById('balance').textContent = balance;
  document.getElementById('auth').style.display = 'none';
  document.getElementById('game').style.display = 'block';
  updateLeaderboard();
}

function deposit(){
  const amount = parseInt(document.getElementById('depositAmount').value);
  if(amount > 0){
    balance += amount;
    updateUI("បានដាក់ " + amount + " coins! ✅");
  } else showMessage("ចំនួនមិនត្រឹមត្រូវ ❌");
}

function withdraw(){
  const amount = parseInt(document.getElementById('withdrawAmount').value);
  if(amount > 0 && amount <= balance){
    balance -= amount;
    updateUI("បានដក " + amount + " coins! ✅");
  } else showMessage("ចំនួនមិនត្រឹមត្រូវ ❌");
}

function playGame(){
  const win = Math.random() > 0.5;
  if(win){ balance += 10; updateUI("🎉 ឈ្នះ 10 coins!"); }
  else { balance -= 5; updateUI("❌ បរាជ័យ, បានដក 5 coins"); }
}

function updateUI(msg=""){
  document.getElementById('balance').textContent = balance;
  showMessage(msg);
  savePlayer();
  updateLeaderboard();
}

function showMessage(msg){
  document.getElementById('message').textContent = msg;
}

function savePlayer(){
  localStorage.setItem(player, JSON.stringify({balance}));
}

function updateLeaderboard(){
  // add/update player
  let existing = leaderboard.find(l => l.name===player);
  if(existing){ existing.balance = balance; } 
  else { leaderboard.push({name:player,balance}); }
  leaderboard.sort((a,b)=>b.balance - a.balance);
  localStorage.setItem('leaderboard', JSON.stringify(leaderboard));

  let html = "";
  leaderboard.forEach((p,i)=>{
    html += (i+1) + ". " + p.name + " - " + p.balance + " coins<br>";
  });
  document.getElementById('leaderboard').innerHTML = html;
}
</script>

</body>
</html>