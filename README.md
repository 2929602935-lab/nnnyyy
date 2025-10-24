<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>姐姐</title>
    <style>
        /* 简单样式 */
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 200px;
            background-color: #f5f5f5;
        }
        .title {
            color: #2c3e50;
        }
        #btn {
            padding: 30px 60px;
            border: none;
            background-color: #3498db;
            color: white;
            cursor: pointer;
            border-radius: 5px;
        }
        #btn:hover {
            background-color: #2980b9;
        }
    </style>
</head>
<body>
    <h1 class="title">倪盈！生日快乐！</h1>
    <p>永远18！</p>
    <button id="btn">点击我</button>

    <script>
        // 简单交互：点击按钮修改标题颜色
        const btn = document.getElementById('btn');
        const title = document.querySelector('.title');
        
        btn.addEventListener('click', () => {
            const colors = ['#e74c3c', '#2ecc71', '#f39c12'];
            const randomColor = colors[Math.floor(Math.random() * colors.length)];
            title.style.color = randomColor;
        });
    </script>
</body>
</html>

