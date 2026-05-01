<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Educational Practice Website</title>
<style>
  body {
    font-family: Arial, sans-serif;
    margin: 20px;
  }
  h1 {
    text-align: center;
  }
  .section {
    margin-bottom: 40px;
  }
  .activity {
    border: 1px solid #ccc;
    padding: 15px;
    border-radius: 8px;
  }
  #reading-text {
    font-size: 1.2em;
    margin-bottom: 10px;
  }
  button {
    padding: 8px 16px;
    font-size: 1em;
    cursor: pointer;
    margin-top: 10px;
  }
  #reading-score {
    font-weight: bold;
  }
  #writing-area {
    width: 100%;
    height: 100px;
  }
  #drawing-canvas {
    border: 1px solid #000;
    cursor: crosshair;
  }
</style>
</head>
<body>

<h1>Educational Practice Website</h1>

<div class="section" id="reading-section">
  <h2>Reading Practice</h2>
  <div class="activity">
    <div id="reading-text">Welcome! Click "Next" to start reading practice.</div>
    <button id="reading-next">Next</button>
    <p>Points: <span id="reading-score">0</span></p>
  </div>
</div>

<div class="section" id="writing-section">
  <h2>Writing Practice</h2>
  <div class="activity">
    <p>Write your practice sentence below:</p>
    <textarea id="writing-area" placeholder="Type your sentence here..."></textarea>
    <br/><br/>
    <button id="submit-writing">Submit</button>
  </div>
</div>

<div class="section" id="drawing-section">
  <h2>Drawing Practice</h2>
  <div class="activity">
    <canvas id="drawing-canvas" width="400" height="300"></canvas>
    <br/>
    <button id="clear-canvas">Clear Drawing</button>
    <button id="draw-star">Draw a Star</button>
  </div>
</div>

<script>
  // Reading Practice with harder passages and points
  const readingTexts = [
    {
      text: "The quick brown fox jumps over the lazy dog.",
      points: 1
    },
    {
      text: "In the midst of chaos, there is also opportunity. Seize the moment and learn from every experience.",
      points: 3
    },
    {
      text: "Mathematics is not about numbers, equations, computations, or algorithms: it is about understanding.",
      points: 4
    },
    {
      text: "The history of science is a story of discovery, curiosity, and perseverance. Keep exploring new ideas.",
      points: 5
    }
  ];
  let readingIndex = 0;
  let totalPoints = 0;
  const readingTextDiv = document.getElementById('reading-text');
  const readingNextBtn = document.getElementById('reading-next');
  const readingScoreSpan = document.getElementById('reading-score');

  readingNextBtn.addEventListener('click', () => {
    const current = readingTexts[readingIndex];
    readingTextDiv.textContent = current.text;
    // Add points for correct reading (simulate correct reading)
    totalPoints += current.points;
    readingScoreSpan.textContent = totalPoints;
    readingIndex = (readingIndex + 1) % readingTexts.length;
  });

  // Initialize first reading
  readingTextDiv.textContent = "Welcome! Click 'Next' to start reading practice.";
  document.getElementById('reading-score').textContent = totalPoints;

  // Writing Practice
  const submitWritingBtn = document.getElementById('submit-writing');
  const writingArea = document.getElementById('writing-area');

  submitWritingBtn.addEventListener('click', () => {
    const userText = writingArea.value.trim();
    if (userText) {
      alert("Great job! You wrote: " + userText);
      writingArea.value = '';
    } else {
      alert("Please write something before submitting.");
    }
  });

  // Drawing Practice
  const canvas = document.getElementById('drawing-canvas');
  const ctx = canvas.getContext('2d');
  let isDrawing = false;

  canvas.addEventListener('mousedown', () => { isDrawing = true; });
  canvas.addEventListener('mouseup', () => { isDrawing = false; ctx.beginPath(); });
  canvas.addEventListener('mouseout', () => { isDrawing = false; ctx.beginPath(); });
  canvas.addEventListener('mousemove', draw);

  function draw(e) {
    if (!isDrawing) return;
    ctx.lineWidth = 3;
    ctx.lineCap = 'round';
    ctx.strokeStyle = '#000';

    ctx.lineTo(e.offsetX, e.offsetY);
    ctx.stroke();
    ctx.beginPath();
    ctx.moveTo(e.offsetX, e.offsetY);
  }

  document.getElementById('clear-canvas').addEventListener('click', () => {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
  });

  // Draw a specific shape (Star)
  document.getElementById('draw-star').addEventListener('click', () => {
    drawStar();
  });

  function drawStar() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    const cx = canvas.width / 2;
    const cy = canvas.height / 2;
    const spikes = 5;
    const outerRadius = 100;
    const innerRadius = 50;
    let rot = Math.PI / 2 * 3;
    let step = Math.PI / spikes;

    ctx.beginPath();
    ctx.moveTo(cx, cy - outerRadius);
    for (let i = 0; i < spikes; i++) {
      ctx.lineTo(cx + Math.cos(rot) * outerRadius, cy + Math.sin(rot) * outerRadius);
      rot += step;

      ctx.lineTo(cx + Math.cos(rot) * innerRadius, cy + Math.sin(rot) * innerRadius);
      rot += step;
    }
    ctx.lineTo(cx, cy - outerRadius);
    ctx.closePath();
    ctx.fillStyle = 'gold';
    ctx.fill();
  }
</script>

</body>
</html>
