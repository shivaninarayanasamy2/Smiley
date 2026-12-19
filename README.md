# Ex07 Smiley Drawing using HTML5 Canvas
## Date:19.12.2026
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
    <title>Smiley Face Colour Studio</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 30px 15px;
            min-height: 100vh;
            font-family: Arial, sans-serif;
            background: #eaf4ff;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: background 0.3s;
        }

        .container {
            width: 100%;
            max-width: 900px;
            background: white;
            padding: 30px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.12);
        }

        h1 {
            color: #174a7e;
            margin-bottom: 10px;
        }

        h2 {
            color: #174a7e;
            margin-top: 25px;
        }

        .subtitle {
            color: #60738a;
        }

        /* Colour theme buttons */
        .palette {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(135px, 1fr));
            gap: 12px;
            margin: 20px 0;
        }

        .theme {
            padding: 15px 8px;
            border: 2px solid #dce5ef;
            border-radius: 14px;
            background: white;
            cursor: pointer;
            font-weight: bold;
            color: #34445a;
            transition: 0.3s;
        }

        .theme:hover {
            transform: translateY(-3px);
        }

        .theme.active {
            border-color: #2869a6;
            box-shadow: 0 0 0 3px #2869a622;
        }

        .swatches {
            display: flex;
            justify-content: center;
            gap: 6px;
            margin-bottom: 10px;
        }

        .swatches span {
            width: 24px;
            height: 24px;
            border-radius: 50%;
            border: 1px solid #ddd;
        }

        /* Canvas styling */
        canvas {
            display: block;
            width: 100%;
            max-width: 520px;
            height: auto;
            margin: 20px auto;
            border: 3px solid #9dbbd8;
            border-radius: 16px;
            background: white;
        }

        .custom {
            margin: 20px;
        }

        input[type="color"] {
            width: 50px;
            height: 35px;
            cursor: pointer;
            border: none;
        }

        #selected {
            color: #174a7e;
            font-weight: bold;
        }

        footer {
            margin-top: 20px;
            color: #8290a0;
            font-size: 13px;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>😊 Smiley Face Colour Studio</h1>

    <p class="subtitle">
        Choose a colour theme and watch the smiley face change instantly!
    </p>

    <h2>Select a Colour Theme</h2>

    <div class="palette">

        <button class="theme active" data-theme="ocean">
            <div class="swatches">
                <span style="background:#eaf4ff"></span>
                <span style="background:#ffd43b"></span>
                <span style="background:#174a7e"></span>
            </div>
            Ocean Blue
        </button>

        <button class="theme" data-theme="pink">
            <div class="swatches">
                <span style="background:#fce7f3"></span>
                <span style="background:#ffcfda"></span>
                <span style="background:#9d174d"></span>
            </div>
            Pink Blossom
        </button>

        <button class="theme" data-theme="mint">
            <div class="swatches">
                <span style="background:#e8f8ef"></span>
                <span style="background:#ffe066"></span>
                <span style="background:#176b45"></span>
            </div>
            Mint Green
        </button>

        <button class="theme" data-theme="sunset">
            <div class="swatches">
                <span style="background:#fff1dc"></span>
                <span style="background:#ffc15a"></span>
                <span style="background:#a34b16"></span>
            </div>
            Sunset Orange
        </button>

        <button class="theme" data-theme="lavender">
            <div class="swatches">
                <span style="background:#ede9fe"></span>
                <span style="background:#ffe17a"></span>
                <span style="background:#5b3c99"></span>
            </div>
            Lavender Dream
        </button>

    </div>

    <div class="custom">
        <label for="customBg">
            <b>Or choose your own page background:</b>
        </label>

        <input type="color" id="customBg" value="#eaf4ff">
    </div>

    <h2>Your Smiley Face</h2>

    <canvas id="smileyCanvas"
            width="520"
            height="330">
    </canvas>

    <p id="selected">Selected theme: Ocean Blue</p>

    <footer>
        HTML5 Canvas | CSS | JavaScript
    </footer>

</div>

<script>

    // Step 1: Get the Canvas element
    const canvas = document.getElementById("smileyCanvas");

    // Step 2: Get the 2D drawing context
    const ctx = canvas.getContext("2d");

    // Step 3: Define different colour themes
    const themes = {

        ocean: {
            name: "Ocean Blue",
            page: "#eaf4ff",
            face: "#ffd43b",
            outline: "#d69b00",
            features: "#174a7e",
            nose: "#ff9f1c",
            canvas: "#ffffff"
        },

        pink: {
            name: "Pink Blossom",
            page: "#fce7f3",
            face: "#ffcfda",
            outline: "#e8799b",
            features: "#55213a",
            nose: "#f28bab",
            canvas: "#fff7fb"
        },

        mint: {
            name: "Mint Green",
            page: "#e8f8ef",
            face: "#ffe066",
            outline: "#c59a00",
            features: "#164b36",
            nose: "#f4a261",
            canvas: "#f7fff9"
        },

        sunset: {
            name: "Sunset Orange",
            page: "#fff1dc",
            face: "#ffc15a",
            outline: "#d87524",
            features: "#71350e",
            nose: "#e76f51",
            canvas: "#fffaf2"
        },

        lavender: {
            name: "Lavender Dream",
            page: "#ede9fe",
            face: "#ffe17a",
            outline: "#a78bfa",
            features: "#49336f",
            nose: "#c084fc",
            canvas: "#faf8ff"
        }

    };

    // Step 4: Draw the smiley face using Canvas
    function drawSmiley(t) {

        ctx.clearRect(0, 0, canvas.width, canvas.height);

        ctx.fillStyle = t.canvas;
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        // Draw circular face
        ctx.beginPath();
        ctx.arc(260, 165, 118, 0, Math.PI * 2);
        ctx.fillStyle = t.face;
        ctx.fill();

        ctx.lineWidth = 5;
        ctx.strokeStyle = t.outline;
        ctx.stroke();

        // Draw left eye
        ctx.beginPath();
        ctx.arc(218, 130, 10, 0, Math.PI * 2);
        ctx.fillStyle = t.features;
        ctx.fill();

        // Draw right eye
        ctx.beginPath();
        ctx.arc(302, 130, 10, 0, Math.PI * 2);
        ctx.fill();

        // Draw nose
        ctx.beginPath();
        ctx.arc(260, 169, 9, 0, Math.PI * 2);
        ctx.fillStyle = t.nose;
        ctx.fill();

        // Draw smiling mouth
        ctx.beginPath();
        ctx.arc(
            260, 165, 73,
            0.22 * Math.PI,
            0.78 * Math.PI
        );

        ctx.strokeStyle = t.features;
        ctx.lineWidth = 8;
        ctx.lineCap = "round";
        ctx.stroke();
    }

    // Step 5: Change theme when a button is clicked
    function selectTheme(key) {

        const t = themes[key];

        document.body.style.background = t.page;

        document.querySelectorAll(".theme").forEach(button => {
            button.classList.toggle(
                "active",
                button.dataset.theme === key
            );
        });

        document.getElementById("customBg").value = t.page;

        document.getElementById("selected").textContent =
            "Selected theme: " + t.name;

        drawSmiley(t);
    }

    // Add click event to all colour buttons
    document.querySelectorAll(".theme").forEach(button => {

        button.addEventListener("click", function() {
            selectTheme(this.dataset.theme);
        });

    });

    // Custom background colour selection
    document.getElementById("customBg").addEventListener(
        "input",
        function(event) {

            document.body.style.background = event.target.value;

            document.querySelectorAll(".theme").forEach(button => {
                button.classList.remove("active");
            });

            document.getElementById("selected").textContent =
                "Selected theme: Custom background";

        }
    );

    // Step 6: Display the default smiley face
    selectTheme("ocean");

</script>

</body>
</html>


```


## OUTPUT


<img width="1912" height="962" alt="image" src="https://github.com/user-attachments/assets/70dfd4dc-64a1-42f6-b8da-4e40094c913a" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
