<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tic Tac Toe - M & L</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<h1>✨ Tic Tac Toe: M & L ✨</h1>

<div id="player-setup">
  <h2>Enter Players' Names</h2>
  <input type="text" id="player1-name" placeholder="Player 1 Name (🍕)">
  <input type="text" id="player2-name" placeholder="Player 2 Name (🍩)">
  <button id="start-btn">Start Game</button>
</div>

<div id="game-container" style="display:none;">
  <div id="turn-display">
    Turn: <span id="current-player"></span>
  </div>

  <div id="game-board"></div>

  <div id="scoreboard">
    <p>
      <span id="p1-score">0</span> | 
      <span id="p2-score">0</span>
    </p>
  </div>

  <div id="popup-win">🎉 Winner! 🎉</div>

  <div id="buttons">
    <button id="restart-btn">Restart</button>
    <button id="newgame-btn">New Game</button>
  </div>

  <h2>Leaderboard</h2>
  <ul id="leaderboard"></ul>
</div>

<!-- Sounds -->
<audio id="click-sound" src="https://www.soundjay.com/button/sounds/button-16.mp3"></audio>
<audio id="win-sound" src="https://www.soundjay.com/misc/sounds/bell-ringing-01.mp3"></audio>

<script src="script.js"></script>
</body>
</html>

body {
  font-family: sans-serif;
  text-align: center;
  background: linear-gradient(to bottom, #8b0000, #ff0000);
  color: white;
  margin: 0;
  padding: 0;
  overflow-x: hidden;
  position: relative;
}

h1 {
  margin-top: 20px;
  font-size: 2em;
  text-shadow: 2px 2px 5px #000;
}

#player-setup input {
  margin: 5px;
  padding: 8px;
  font-size: 16px;
  border-radius: 5px;
  border: none;
}

button {
  padding: 10px 15px;
  margin: 5px;
  border-radius: 5px;
  border: none;
  font-size: 16px;
  cursor: pointer;
  background-color: #ff4500;
  color: white;
  font-weight: bold;
}

button:hover {
  background-color: #ff6347;
}

#game-board {
  display: grid;
  grid-template-columns: repeat(3, 20vw);
  grid-template-rows: repeat(3, 20vw);
  gap: 5px;
  justify-content: center;
  margin: 20px auto;
  max-width: 90vw;
}

.square {
  background-color: #8b0000;
  border-radius: 5px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 8vw;
  cursor: pointer;
  user-select: none;
  transition: transform 0.2s, background-color 0.2s, box-shadow 0.2s;
}

.square:hover {
  transform: scale(1.1);
  background-color: #ff4500;
}

.square.highlight-player1 { box-shadow: 0 0 15px 5px yellow; }
.square.highlight-player2 { box-shadow: 0 0 15px 5px blue; }

#turn-display {
  font-size: 18px;
  margin-top: 10px;
}

#scoreboard p { font-size: 16px; font-weight: bold; }
#popup-win { display: none; font-size: 28px; font-weight: bold; color: #00ff00; margin: 10px; }

.confetti {
  position: absolute;
  width: 10px;
  height: 10px;
  opacity: 0.7;
  pointer-events: none;
  animation: fall 3s linear infinite;
}

@keyframes fall {
  0% { transform: translateY(0px) rotate(0deg); }
  100% { transform: translateY(100vh) rotate(360deg); }
}

.sparkle {
  position: absolute;
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: yellow;
  opacity: 0.8;
  animation: sparkle 2s infinite;
}

@keyframes sparkle {
  0% { transform: translateY(0) scale(0.5); opacity: 0.8; }
  50% { transform: translateY(-20px) scale(1); opacity: 1; }
  100% { transform: translateY(0) scale(0.5); opacity: 0.8; }
}

@media(max-width:600px){
  .square { font-size: 16vw; }
  #game-board { grid-template-columns: repeat(3, 28vw); grid-template-rows: repeat(3, 28vw);}
}

// DOM Elements
const startBtn = document.getElementById("start-btn");
const playerSetup = document.getElementById("player-setup");
const gameContainer = document.getElementById("game-container");
const currentPlayerDisplay = document.getElementById("current-player");
const gameBoard = document.getElementById("game-board");
const popupWin = document.getElementById("popup-win");
const restartBtn = document.getElementById("restart-btn");
const newgameBtn = document.getElementById("newgame-btn");
const p1ScoreEl = document.getElementById("p1-score");
const p2ScoreEl = document.getElementById("p2-score");
const leaderboardEl = document.getElementById("leaderboard");

// Sounds
const clickSound = document.getElementById("click-sound");
const winSound = document.getElementById("win-sound");

// Game variables
let players = [];
let currentPlayer = 0; // 0=M, 1=L
const rows = 3;
const cols = 3;
let board = [];
let scores = [0,0];
const highlightClasses = ["highlight-player1","highlight-player2"];

// --- Start Game ---
startBtn.addEventListener("click", ()=>{
    const p1 = document.getElementById("player1-name").value || "Player1";
    const p2 = document.getElementById("player2-name").value || "Player2";
    players = [p1,p2];
    playerSetup.style.display = "none";
    gameContainer.style.display = "block";
    currentPlayerDisplay.textContent = players[currentPlayer];
    initBoard();
    createSparkles();
    updateLeaderboard();
});

// --- Initialize Board ---
function initBoard(){
    gameBoard.innerHTML = "";
    board = [];
    for(let r=0;r<rows;r++){
        board[r]=[];
        for(let c=0;c<cols;c++){
            board[r][c]="";
            const sq = document.createElement("div");
            sq.classList.add("square");
            sq.dataset.row=r;
            sq.dataset.col=c;
            sq.addEventListener("click", squareClick);
            gameBoard.appendChild(sq);
        }
    }
}

// --- Handle Click ---
function squareClick(){
    const r=parseInt(this.dataset.row);
    const c=parseInt(this.dataset.col);
    if(board[r][c]!=="") return;

    const letter = currentPlayer===0?"🍕":"🍩";
    board[r][c]=letter;
    this.textContent=letter;
    if(clickSound) clickSound.play();

    if(checkWinner()){
        endGame();
    } else {
        nextPlayer();
    }
}

// --- Next Player ---
function nextPlayer(){
    currentPlayer = (currentPlayer+1)%2;
    currentPlayerDisplay.textContent = players[currentPlayer];
}

// --- Check Winner ---
function checkWinner(){
    const lines=[
        // Rows
        [[0,0],[0,1],[0,2]],
        [[1,0],[1,1],[1,2]],
        [[2,0],[2,1],[2,2]],
        // Columns
        [[0,0],[1,0],[2,0]],
        [[0,1],[1,1],[2,1]],
        [[0,2],[1,2],[2,2]],
        // Diagonals
        [[0,0],[1,1],[2,2]],
        [[0,2],[1,1],[2,0]]
    ];

    for(const line of lines){
        const [a,b,c] = line;
        if(board[a[0]][a[1]]!=="" &&
           board[a[0]][a[1]]===board[b[0]][b[1]] &&
           board[a[0]][a[1]]===board[c[0]][c[1]]){
            highlightLine(line,currentPlayer);
            return true;
        }
    }

    // Check tie
    if(board.flat().every(x=>x!=="")) return true;
    return false;
}

// --- Highlight Line ---
function highlightLine(cells,playerIdx){
    cells.forEach(([r,c])=>{
        const sq=document.querySelector(`.square[data-row="${r}"][data-col="${c}"]`);
        if(sq) sq.classList.add(highlightClasses[playerIdx]);
    });
}

// --- End Game ---
function endGame(){
    popupWin.textContent=`🎉 ${players[currentPlayer]} Wins! 🎉`;
    popupWin.style.display="block";
    if(winSound) winSound.play();
    createConfetti();
    scores[currentPlayer]++;
    updateScores();
    saveLeaderboard(players[currentPlayer],scores[currentPlayer]);
}

// --- Update Scores ---
function updateScores(){
    p1ScoreEl.textContent = scores[0];
    p2ScoreEl.textContent = scores[1];
}

// --- Confetti ---
function createConfetti(){
    for(let i=0;i<50;i++){
        const c = document.createElement("div");
        c.classList.add("confetti");
        c.style.left = Math.random()*100 + "vw";
        c.style.backgroundColor = `hsl(${Math.random()*360},100%,50%)`;
        c.style.animationDuration = (2+Math.random()*2) + "s";
        document.body.appendChild(c);
        setTimeout(()=>c.remove(),3000);
    }
}

// --- Sparkles ---
function createSparkles(){
    for(let i=0;i<30;i++){
        const s=document.createElement("div");
        s.classList.add("sparkle");
        s.style.left=Math.random()*100+"vw";
        s.style.top=Math.random()*100+"vh";
        s.style.animationDuration=(1+Math.random()*2)+"s";
        document.body.appendChild(s);
    }
}

// --- Restart ---
restartBtn.addEventListener("click", ()=>{
    popupWin.style.display="none";
    currentPlayer=0;
    currentPlayerDisplay.textContent=players[currentPlayer];
    initBoard();
});

// --- New Game ---
newgameBtn.addEventListener("click", ()=>{
    location.reload();
});

// --- Leaderboard ---
function saveLeaderboard(name,score){
    let leaderboard=JSON.parse(localStorage.getItem("tic-leaderboard"))||[];
    leaderboard.push({name,score});
    leaderboard.sort((a,b)=>b.score-a.score);
    if(leaderboard.length>5) leaderboard=leaderboard.slice(0,5);
    localStorage.setItem("tic-leaderboard",JSON.stringify(leaderboard));
    updateLeaderboard();
}

function updateLeaderboard(){
    let leaderboard=JSON.parse(localStorage.getItem("tic-leaderboard"))||[];
    leaderboardEl.innerHTML="";
    leaderboard.forEach(entry=>{
        const li=document.createElement("li");
        li.textContent=`${entry.name}: ${entry.score} wins`;
        leaderboardEl.appendChild(li);
    });
}






