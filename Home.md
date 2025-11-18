Welcome to the Mini-Schools wiki!
<!DOCTYPE html>
<html lang="km">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini Schools - សិក្សាសម្រាប់សិស្សបឋម</title>
<style>
  body {
    font-family: "Khmer OS", Arial, sans-serif;
    margin: 0; padding: 0;
    background-color: #fefefe;
    color: #333;
  }
  header {
    background-color: #4CAF50;
    color: white;
    padding: 20px;
    text-align: center;
  }
  nav {
    display: flex;
    justify-content: center;
    background-color: #2E7D32;
  }
  nav a {
    color: white;
    padding: 14px 20px;
    text-decoration: none;
    text-align: center;
  }
  nav a:hover {
    background-color: #1B5E20;
  }
  .container {
    padding: 20px;
    max-width: 1000px;
    margin: auto;
  }
  h2 { color: #2E7D32; }
  .subjects {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    margin-top: 20px;
  }
  .subject {
    flex: 1 1 250px;
    background-color: #C8E6C9;
    padding: 20px;
    border-radius: 10px;
    text-align: center;
    cursor: pointer;
    transition: transform 0.2s;
  }
  .subject:hover { transform: scale(1.05); }
  .subject img { width: 100px; height: 100px; margin-bottom: 10px; }
  .quiz { margin-top: 40px; }
  .quiz button {
    background-color: #4CAF50; color: white;
    border: none; padding: 10px 20px;
    cursor: pointer; border-radius: 5px; margin: 5px;
  }
  .quiz button:hover { background-color: #45a049; }
  footer {
    text-align: center; padding: 20px;
    background-color: #2E7D32; color: white;
    margin-top: 40px;
  }
</style>
</head>
<body>

<header>
  <h1>Mini Schools 📚</h1>
  <p>សិក្សា និងស្វែងយល់សម្រាប់សិស្សបឋម</p>
</header>

<nav>
  <a href="#home">ទំព័រដើម</a>
  <a href="#subjects">មុខវិជ្ជា</a>
  <a href="#quiz">សំណួរ</a>
</nav>

<div class="container" id="home">
  <h2>សូមស្វាគមន៍ទៅ Mini Schools!</h2>
  <p>វេបសាយនេះបង្កើតឡើងសម្រាប់សិស្សបឋមសិក្សា ដើម្បីរៀន Math, Khmer និង English ក្នុងវិធីសាមញ្ញ និងកំសាន្ត។</p>
</div>

<div class="container" id="subjects">
  <h2>មុខវិជ្ជា</h2>
  <div class="subjects">
    <div class="subject" onclick="playSound('math')">
      <img src="https://i.ibb.co/0jQYwzG/math.png" alt="Math">
      <h3>Math</h3>
      <p>រៀនគណិតវិទ្យាដោយកំសាន្ត</p>
    </div>
    <div class="subject" onclick="playSound('khmer')">
      <img src="https://i.ibb.co/FbDg8P5/khmer.png" alt="Khmer">
      <h3>Khmer</h3>
      <p>អក្សរខ្មែរ និងសម្រង់សរសេរ</p>
    </div>
    <div class="subject" onclick="playSound('english')">
      <img src="https://i.ibb.co/F0q2wRn/english.png" alt="English">
      <h3>English</h3>
      <p>ពាក្យថ្មី និងសំនួរសាមញ្ញ</p>
    </div>
  </div>
</div>

<div class="container quiz" id="quiz">
  <h2>សំណួរសាកល្បងសាមញ្ញ</h2>
  <p>សំនួរ: 2 + 3 = ?</p>
  <button onclick="checkAnswer(5)">5</button>
  <button onclick="checkAnswer(4)">4</button>
  <button onclick="checkAnswer(6)">6</button>
  <p id="quizResult"></p>
</div>

<footer>
  <p>© 2025 Mini Schools | ទំនាក់ទំនង: minischool@example.com</p>
</footer>

<!-- Sounds -->
<audio id="correctSound" src="https://freesound.org/data/previews/320/320181_5260877-lq.mp3"></audio>
<audio id="wrongSound" src="https://freesound.org/data/previews/331/331912_3248244-lq.mp3"></audio>
<audio id="mathSound" src="https://freesound.org/data/previews/337/337049_5260877-lq.mp3"></audio>
<audio id="khmerSound" src="https://freesound.org/data/previews/337/337050_5260877-lq.mp3"></audio>
<audio id="englishSound" src="https://freesound.org/data/previews/337/337051_5260877-lq.mp3"></audio>

<script>
function checkAnswer(answer) {
  const result = document.getElementById('quizResult');
  const correctSound = document.getElementById('correctSound');
  const wrongSound = document.getElementById('wrongSound');
  if(answer === 5){
    result.textContent = "ត្រឹមត្រូវ! 🎉";
    result.style.color = "green";
    correctSound.play();
  } else {
    result.textContent = "ខុស, សូមព្យាយាមម្ដងទៀត ❌";
    result.style.color = "red";
    wrongSound.play();
  }
}

function playSound(subject) {
  if(subject === 'math') document.getElementById('mathSound').play();
  if(subject === 'khmer') document.getElementById('khmerSound').play();
  if(subject === 'english') document.getElementById('englishSound').play();
}
</script>

</body>
</html>