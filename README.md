# assessment-4-
// Prompt Quizzer - A Quiz Game
// Run this code in the browser console (paste it and press Enter).

// 1. Quiz questions array: each item is an object with a question and an answer
const quizQuestions = [
  { question: "What is the capital of France?", answer: "Paris" },
  { question: "Which planet is known as the Red Planet?", answer: "Mars" },
  { question: "What is 5 + 7?", answer: "12" },
  { question: "Which language is used to style web pages?", answer: "CSS" },
  { question: "Which language is used for web development logic in the browser?", answer: "JavaScript" }
];

// Returns a message based on how well the user scored
function getScoreMessage(score, total) {
  const percentage = (score / total) * 100;
  if (percentage === 100) {
    return "Perfect score! Excellent work!";
  } else if (percentage >= 60) {
    return "Good job! Keep practicing.";
  } else {
    return "Don't give up! Try again to improve.";
  }
}

// 2. Function that runs the whole quiz
function runQuiz() {
  // 3. Score initialization
  let score = 0;

  // 4. Loop through each question using a for loop
  for (let i = 0; i < quizQuestions.length; i++) {
    // 5. Prompt the user for input
    const userAnswer = prompt(
      "Question " + (i + 1) + " of " + quizQuestions.length + ":\n" + quizQuestions[i].question
    );

    // If the user clicks Cancel, prompt() returns null, so stop the quiz
    if (userAnswer === null) {
      alert("Quiz cancelled. Your score so far: " + score + " out of " + quizQuestions.length);
      return;
    }

    // 6. Normalize both answers (lowercase and no extra spaces)
    const cleanUserAnswer = userAnswer.toLowerCase().trim();
    const cleanCorrectAnswer = quizQuestions[i].answer.toLowerCase().trim();

    // 7. Check the answer with an if-else statement
    if (cleanUserAnswer === cleanCorrectAnswer) {
      score++;
      // 8. Immediate feedback for a correct answer
      alert("Correct!");
    } else {
      // 8. Immediate feedback for a wrong answer, showing the right one
      alert("Wrong! The correct answer is: " + quizQuestions[i].answer);
    }
  }

  // 9. Display the final score
  alert(
    "Quiz Over! Your final score is " + score + " out of " + quizQuestions.length +
    "\n" + getScoreMessage(score, quizQuestions.length)
  );

  // Restart option
  if (confirm("Do you want to play again?")) {
    runQuiz();
  }
}

// 10. Start the quiz
runQuiz();
