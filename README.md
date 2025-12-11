# Aafano
Aafano Quiz
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aafano Quiz</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- Header -->
    <header>
        <h1>Aafano Quiz</h1>
        <nav>
            <a href="#">Home</a>
            <a href="#">Quizzes</a>
            <a href="#">About</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h2>Welcome to Aafano Quiz</h2>
        <p>Test your knowledge and improve your learning!</p>
    </section>

    <!-- Quiz Section -->
    <main>
        <section class="quiz" id="quiz">
            <!-- Question 1 -->
            <div class="question">
                <h3>1. What is the capital of India?</h3>
                <label><input type="radio" name="q1" value="Mumbai"> Mumbai</label><br>
                <label><input type="radio" name="q1" value="New Delhi"> New Delhi</label><br>
                <label><input type="radio" name="q1" value="Kolkata"> Kolkata</label>
            </div>

            <!-- Question 2 -->
            <div class="question">
                <h3>2. Which planet is known as the Red Planet?</h3>
                <label><input type="radio" name="q2" value="Mars"> Mars</label><br>
                <label><input type="radio" name="q2" value="Venus"> Venus</label><br>
                <label><input type="radio" name="q2" value="Jupiter"> Jupiter</label>
            </div>

            <button onclick="checkQuiz()">Submit</button>
            <p id="result"></p>
        </section>
    </main>

    <!-- Footer -->
    <footer>
        <p>© 2025 Aafano Quiz</p>
    </footer>

    <!-- JavaScript -->
    <script>
        function checkQuiz() {
            let score = 0;
            if(document.querySelector('input[name="q1"]:checked')?.value === "New Delhi") score++;
            if(document.querySelector('input[name="q2"]:checked')?.value === "Mars") score++;
            document.getElementById("result").innerText = "Your Score: " + score + "/2";
        }
    </script>
</body>
</html>
