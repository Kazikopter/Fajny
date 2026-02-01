<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <title>💖 Walentynka 💖</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #ff9a9e, #fad0c4);
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
        }

        .box {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        h1 {
            margin-bottom: 30px;
        }

        button {
            font-size: 20px;
            padding: 12px 25px;
            margin: 10px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
        }

        #yes {
            background-color: #ff4d6d;
            color: white;
        }

        #no {
            background-color: #999;
            color: white;
            position: absolute;
        }
    </style>
</head>
<body>

<div class="box">
    <h1>💘 Czy zostaniesz moją walentynką? 💘</h1>
    <button id="yes" onclick="yesClick()">TAK 💖</button>
    <button id="no">NIE 🙈</button>
</div>

<script>
    const noBtn = document.getElementById("no");

    noBtn.addEventListener("mouseover", () => {
        const x = Math.random() * (window.innerWidth - noBtn.clientWidth);
        const y = Math.random() * (window.innerHeight - noBtn.clientHeight);
        noBtn.style.left = `${x}px`;
        noBtn.style.top = `${y}px`;
    });

    function yesClick() {
        document.body.innerHTML = `
            <div style="
                font-family: Arial;
                background: linear-gradient(135deg, #ff9a9e, #fad0c4);
                height: 100vh;
                display: flex;
                align-items: center;
                justify-content: center;
                text-align: center;
            ">
                <h1>🥰 Wiedziałem! Szczęśliwych Walentynek 💖</h1>
            </div>
        `;
    }
</script>

</body>
</html>
