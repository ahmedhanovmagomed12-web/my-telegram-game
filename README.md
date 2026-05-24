<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Мой Кликер</title>
    <style>
        body { text-align: center; font-family: sans-serif; padding-top: 50px; }
        #score { font-size: 40px; }
        button { padding: 20px 40px; font-size: 20px; }
    </style>
</head>
<body>
    <h1>Игра Кликер</h1>
    <div id="score">0</div>
    <button onclick="clickButton()">Клик!</button>

    <script>
        let count = 0;
        function clickButton() {
            count++;
            document.getElementById('score').innerText = count;
        }
    </script>
</body>
</html>
