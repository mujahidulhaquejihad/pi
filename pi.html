<!DOCTYPE html>
<html>
<head>
    <title>The 3.14 Connection</title>
    <style>
        body { margin: 0; background: #000; color: #fff; font-family: 'Courier New', monospace; overflow: hidden; }
        .controls { 
            position: absolute; top: 20px; left: 20px; z-index: 10; 
            background: rgba(0, 0, 0, 0.9); padding: 20px; 
            border: 2px solid #fff; width: 220px;
        }
        label { display: block; font-size: 12px; margin-bottom: 5px; font-weight: bold; }
        input { width: 100%; background: #000; color: #fff; border: 1px solid #fff; padding: 10px; margin-bottom: 15px; font-size: 1.2em; }
        button { 
            width: 100%; cursor: pointer; padding: 10px; font-weight: bold; border: 1px solid #fff; 
            background: #fff; color: #000; transition: 0.2s; margin-bottom: 5px;
        }
        button:hover { background: #000; color: #fff; }
        .status { font-size: 10px; color: #888; margin-top: 10px; }
    </style>
</head>
<body>

<div class="controls">
    <label>INPUT TARGET VALUE</label>
    <input type="number" id="piVal" value="3.14" step="0.0001">
    
    <button onclick="reset()">RESET DRAWING</button>
    <button onclick="downloadImage()">EXPORT PNG</button>
    
    <div class="status" id="hint">
        Status: <span id="syncStatus">Calculating...</span>
    </div>
</div>

<canvas id="canvas"></canvas>

<script>
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');
    let theta = 0;
    let lastX, lastY;
    
    function resize() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
        reset();
    }

    function reset() {
        theta = 0;
        lastX = null;
        lastY = null;
        ctx.fillStyle = '#000';
        ctx.fillRect(0, 0, canvas.width, canvas.height);
    }

    function downloadImage() {
        const link = document.createElement('a');
        link.download = `connection-${document.getElementById('piVal').value}.png`;
        link.href = canvas.toDataURL();
        link.click();
    }

    window.onresize = resize;
    resize();

    function draw() {
        const cx = canvas.width / 2;
        const cy = canvas.height / 2;
        const r = Math.min(cx, cy) * 0.4; 
        
        const pInput = parseFloat(document.getElementById('piVal').value);
        const statusText = document.getElementById('syncStatus');

        // Logic: Only 3.14 provides the perfect frequency for a closed loop
        // We use 100 steps to complete a cycle (3.14 * 100 / 2 is an integer)
        const x = cx + r * (Math.cos(theta) + Math.cos(pInput * theta));
        const y = cy + r * (Math.sin(theta) + Math.sin(pInput * theta));

        if (lastX !== null) {
            ctx.beginPath();
            ctx.strokeStyle = '#ffffff';
            ctx.lineWidth = 2.5; // Bigger, clearer lines
            ctx.lineCap = 'round';
            ctx.moveTo(lastX, lastY);
            ctx.lineTo(x, y);
            ctx.stroke();
        }

        // Update Status
        if (pInput === 3.14) {
            statusText.innerText = "CONNECTED";
            statusText.style.color = "#00ff00";
        } else {
            statusText.innerText = "DRIFTING...";
            statusText.style.color = "#ff4444";
        }

        lastX = x;
        lastY = y;
        theta += 0.05; 
        
        requestAnimationFrame(draw);
    }

    draw();
</script>
</body>
</html>
