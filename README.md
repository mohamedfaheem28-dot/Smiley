# Ex07 Smiley Drawing using HTML5 Canvas
## Date:17-12-2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Drawing App</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="app">
    <h1>🎨 Drawing App</h1>

    <div class="toolbar">
      <div class="group">
        <label>Shape</label>
        <select id="shape">
          <option value="line">Line</option>
          <option value="circle">Circle</option>
          <option value="rectangle">Rectangle</option>
          <option value="free">Freehand</option>
        </select>
      </div>

      <div class="group">
        <label>Color</label>
        <input type="color" id="color" value="#e63946">
      </div>

      <div class="group">
        <label>Width: <span id="widthValue">4</span></label>
        <input type="range" id="width" min="1" max="30" value="4">
      </div>

      <button id="eraser">Erase</button>
      <button id="clear">Clear Canvas</button>
    </div>

    <canvas id="canvas" width="800" height="500"></canvas>
  </div>
  <script src="script.js"></script>
</body>
</html>
```
```
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #667eea, #764ba2);
  font-family: Arial, sans-serif;
}

.app {
  padding: 20px;
  background: white;
  border-radius: 16px;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.3);
}

h1 {
  margin-bottom: 15px;
  text-align: center;
  color: #333;
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  gap: 15px;
  margin-bottom: 15px;
  padding: 12px;
  background: #f1f3f5;
  border-radius: 10px;
}

.group {
  display: flex;
  flex-direction: column;
  gap: 5px;
  font-size: 13px;
  font-weight: bold;
  color: #555;
}

select, input[type="color"] {
  height: 36px;
  border: 1px solid #ccc;
  border-radius: 6px;
  cursor: pointer;
}

button {
  height: 36px;
  padding: 0 16px;
  font-weight: bold;
  color: white;
  background: #4c6ef5;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

button:hover { filter: brightness(1.15); }
#eraser.active { background: #f08c00; }
#clear { background: #e03131; }

canvas {
  display: block;
  max-width: 100%;
  background: white;
  border: 2px solid #ccc;
  border-radius: 8px;
  cursor: crosshair;
}
```
```
const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');
const shapeSelect = document.getElementById('shape');
const colorInput = document.getElementById('color');
const widthInput = document.getElementById('width');
const widthValue = document.getElementById('widthValue');
const eraserBtn = document.getElementById('eraser');
const clearBtn = document.getElementById('clear');

let drawing = false;
let erasing = false;
let startX = 0;
let startY = 0;
let snapshot = null;

ctx.fillStyle = 'white';
ctx.fillRect(0, 0, canvas.width, canvas.height);
ctx.lineCap = 'round';
ctx.lineJoin = 'round';

function getPos(e) {
  const rect = canvas.getBoundingClientRect();
  return {
    x: (e.clientX - rect.left) * (canvas.width / rect.width),
    y: (e.clientY - rect.top) * (canvas.height / rect.height)
  };
}

function setStyle() {
  ctx.strokeStyle = erasing ? 'white' : colorInput.value;
  ctx.lineWidth = widthInput.value;
}

canvas.addEventListener('mousedown', (e) => {
  const pos = getPos(e);
  drawing = true;
  startX = pos.x;
  startY = pos.y;
  snapshot = ctx.getImageData(0, 0, canvas.width, canvas.height);
  setStyle();
  ctx.beginPath();
  ctx.moveTo(startX, startY);
});

canvas.addEventListener('mousemove', (e) => {
  if (!drawing) return;
  const pos = getPos(e);
  setStyle();

  if (erasing || shapeSelect.value === 'free') {
    ctx.lineTo(pos.x, pos.y);
    ctx.stroke();
    return;
  }

  ctx.putImageData(snapshot, 0, 0);
  ctx.beginPath();

  if (shapeSelect.value === 'line') {
    ctx.moveTo(startX, startY);
    ctx.lineTo(pos.x, pos.y);
  } else if (shapeSelect.value === 'rectangle') {
    ctx.rect(startX, startY, pos.x - startX, pos.y - startY);
  } else if (shapeSelect.value === 'circle') {
    const radius = Math.hypot(pos.x - startX, pos.y - startY);
    ctx.arc(startX, startY, radius, 0, Math.PI * 2);
  }
  ctx.stroke();
});

function stopDrawing() {
  drawing = false;
}
canvas.addEventListener('mouseup', stopDrawing);
canvas.addEventListener('mouseleave', stopDrawing);

widthInput.addEventListener('input', () => {
  widthValue.textContent = widthInput.value;
});

eraserBtn.addEventListener('click', () => {
  erasing = !erasing;
  eraserBtn.classList.toggle('active', erasing);
  eraserBtn.textContent = erasing ? 'Drawing...' : 'Erase';
});

shapeSelect.addEventListener('change', () => {
  erasing = false;
  eraserBtn.classList.remove('active');
  eraserBtn.textContent = 'Erase';
});

clearBtn.addEventListener('click', () => {
  ctx.fillStyle = 'white';
  ctx.fillRect(0, 0, canvas.width, canvas.height);
});
```



## OUTPUT
<img width="951" height="962" alt="image" src="https://github.com/user-attachments/assets/1d217971-66f9-46c0-8937-79de60c547a7" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
