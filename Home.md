<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chúc Mừng Ngày Valentine, Embé Yêu!</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #ffccdd;
            color: #d63384;
            padding: 50px;
        }
        h1 {
            font-size: 3em;
        }
        p {
            font-size: 1.5em;
        }
        .heart {
            font-size: 4em;
            animation: heartbeat 1s infinite;
        }
        @keyframes heartbeat {
            0% { transform: scale(1); }
            50% { transform: scale(1.2); }
            100% { transform: scale(1); }
        }
        .container {
            background: white;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0px 0px 15px rgba(0,0,0,0.2);
            display: inline-block;
        }
    </style>
    <script>
        function checkPassword() {
            var password = prompt("Nhập mật khẩu để xem nội dung:");
            if (password !== "iuanhTít") {
                alert("Mật khẩu không đúng!");
                document.body.innerHTML = "";
            }
        }
    </script>
</head>
<body onload="checkPassword()">
    <div class="container">
        <h1>Chúc Mừng Ngày Valentine, Embé Yêu! ❤️</h1>
        <p>Embé là người đặc biệt nhất trong cuộc đời anh, và anh trân trọng từng khoảnh khắc bên embé.</p>
        <p>Cảm ơn embé vì đã mang đến tình yêu, niềm vui và hạnh phúc cho anh. Anh yêu embé rất nhiều!</p>
        <p class="heart">💖</p>
    </div>
</body>
</html>
