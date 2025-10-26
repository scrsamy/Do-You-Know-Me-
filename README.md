# Do-You-Know-Me-
A quiz to see if they really know you
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quick Quiz 💛</title>
<style>
    body { font-family: Arial; max-width: 600px; margin:auto; padding:20px; background:#FFF7E5; }
    h1 { text-align:center; color:#FF8C42; }
    button { background:#FF8C42; color:white; border:none; padding:12px; border-radius:6px; font-size:16px; width:100%; margin-top:10px; }
    button:hover { background:#FF6F2D; cursor:pointer; }
    .question-box { margin-top:20px; }
    .result { margin-top:10px; font-weight:bold; }
</style>
</head>
<body>

<h1>Quick Quiz 💛</h1>

<div id="quiz-container">
    <div id="question-box" class="question-box"></div>
    <input type="text" id="answer" placeholder="Type your answer here">
    <button onclick="submitAnswer()">Submit</button>
    <p id="feedback" class="result"></p>
</div>

<div id="score-box" style="display:none; text-align:center; margin-top:20px;">
    <h2>🎉 Quiz Complete!</h2>
    <p id="final-score"></p>
</div>

<script>
const quiz = [
    { question: "What is the capital of France?", answer: "Paris" },
    { question: "Which planet is known as the Red Planet?", answer: "Mars" },
    { question: "How many legs does a spider have?", answer: "8" },
    { question: "What is 5 + 7?", answer: "12" },
    { question: "What color do you get by mixing red and blue?", answer: "Purple" }
];

let current = 0;
let score = 0;

function showQuestion() {
    if (current < quiz.length) {
        document.getElementById("question-box").innerText = `Question ${current+1}: ${quiz[current].question}`;
        document.getElementById("answer").value = "";
        document.getElementById("feedback").innerText = "";
    } else {
        document.getElementById("quiz-container").style.display = "none";
        document.getElementById("score-box").style.display = "block";
        document.getElementById("final-score").innerText = `Your score: ${score} / ${quiz.length}`;
    }
}

function submitAnswer() {
    const userAnswer = document.getElementById("answer").value.trim();
    if (userAnswer.toLowerCase() === quiz[current].answer.toLowerCase()) {
        document.getElementById("feedback").innerText = "✅ Correct!";
        score++;
    } else {
        document.getElementById("feedback").innerText = `❌ Wrong! Correct answer: ${quiz[current].answer}`;
    }
    current++;
    setTimeout(showQuestion, 1000); // Show next question after 1 second
}

// Start quiz
showQuestion();
</script>

</body>
</html>
