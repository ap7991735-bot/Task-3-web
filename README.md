# Task-3-web

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Advanced Styling and JavaScript</title>

<style>
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    margin: 0;
    background: #f0f4f8;
    color: #222;
}

header {
    background: #075e68;
    color: white;
    text-align: center;
    padding: 25px;
}

.container {
    width: 85%;
    max-width: 900px;
    margin: 25px auto;
}

.card {
    background: white;
    padding: 25px;
    margin-bottom: 20px;
    border-radius: 10px;
    box-shadow: 0 3px 10px #ccc;
}

button {
    background: #075e68;
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 5px;
    cursor: pointer;
    margin-top: 10px;
}

button:hover {
    background: #098b96;
}

#options button {
    display: block;
    width: 100%;
    text-align: left;
}

#result, #joke {
    margin-top: 15px;
    font-weight: bold;
}

/* Responsive Design */

@media (max-width: 768px) {
    .container {
        width: 95%;
    }

    header {
        padding: 15px;
    }

    .card {
        padding: 15px;
    }
}

@media (max-width: 480px) {
    header h1 {
        font-size: 22px;
    }

    body {
        font-size: 14px;
    }

    button {
        width: 100%;
    }
}
</style>
</head>

<body>

<header>
    <h1>Advanced Styling and JavaScript</h1>
    <p>Responsive Design, Quiz and API</p>
</header>

<div class="container">

    <!-- Responsive Design -->
    <div class="card">
        <h2>1. Responsive Web Design</h2>
        <p>This webpage adjusts automatically
        according to mobile, tablet and desktop screens.</p>
    </div>

    <!-- Interactive Quiz -->
    <div class="card">
        <h2>2. Interactive Quiz</h2>

        <h3 id="question">What does HTML stand for?</h3>

        <div id="options">
            <button onclick="checkAnswer(0)">Hyper Text Markup Language</button>
            <button onclick="checkAnswer(1)">High Text Machine Language</button>
            <button onclick="checkAnswer(2)">Hyper Tool Multi Language</button>
        </div>

        <p id="result"></p>
        <button onclick="nextQuestion()">Next Question</button>
    </div>

    <!-- API Fetch -->
    <div class="card">
        <h2>3. Fetch Data from API</h2>
        <p>Click below to get a random joke from an API.</p>

        <button onclick="getJoke()">Get Random Joke</button>

        <p id="joke">Joke will appear here.</p>
    </div>

</div>

<script>

// Quiz Data

const questions = [
    {
        question: "What does HTML stand for?",
        options: [
            "Hyper Text Markup Language",
            "High Text Machine Language",
            "Hyper Tool Multi Language"
        ],
        answer: 0
    },
    {
        question: "Which language is used for styling?",
        options: ["HTML", "CSS", "JavaScript"],
        answer: 1
    },
    {
        question: "Which language makes a webpage interactive?",
        options: ["CSS", "HTML", "JavaScript"],
        answer: 2
    }
];

let currentQuestion = 0;
let score = 0;
let answered = false;

function loadQuestion() {
    let q = questions[currentQuestion];

    document.getElementById("question").innerText = q.question;

    let html = "";

    q.options.forEach((option, index) => {
        html += `<button onclick="checkAnswer(${index})">${option}</button>`;
    });

    document.getElementById("options").innerHTML = html;
    document.getElementById("result").innerText = "";
    answered = false;
}

function checkAnswer(index) {
    if (answered) return;

    answered = true;

    if (index === questions[currentQuestion].answer) {
        document.getElementById("result").innerText = "Correct Answer!";
        score++;
    } else {
        document.getElementById("result").innerText = "Wrong Answer!";
    }
}

function nextQuestion() {
    if (!answered) {
        document.getElementById("result").innerText =
        "Please select an answer first!";
        return;
    }

    currentQuestion++;

    if (currentQuestion < questions.length) {
        loadQuestion();
    } else {
        document.getElementById("question").innerText =
        "Quiz Completed! Your Score: " + score + "/" + questions.length;

        document.getElementById("options").innerHTML = "";
        document.getElementById("result").innerText = "Thank You!";
    }
}

loadQuestion();

// API Fetch Function

async function getJoke() {
    const jokeElement = document.getElementById("joke");

    jokeElement.innerText = "Loading...";

    try {
        const response = await fetch(
        "https://official-joke-api.appspot.com/random_joke"
        );

        if (!response.ok) {
            throw new Error("API request failed");
        }

        const data = await response.json();

        jokeElement.innerText =
        data.setup + " - " + data.punchline;

    } catch (error) {
        jokeElement.innerText = "Unable to fetch data. Try again.";
    }
}

</script>

</body>
</html>
