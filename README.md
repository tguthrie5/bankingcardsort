# bankingcardsort[banking-card-sort.html](https://github.com/user-attachments/files/23376192/banking-card-sort.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Banking Vocabulary Card Sort</title>
<style>
  body {
    font-family: "Segoe UI", Tahoma, sans-serif;
    background: #f9fafc;
    margin: 40px;
    color: #333;
  }
  h1 {
    text-align: center;
  }
  .container {
    display: flex;
    justify-content: space-between;
    gap: 40px;
  }
  .column {
    width: 48%;
  }
  .sentence, .card {
    border: 1px solid #ccc;
    border-radius: 8px;
    padding: 12px;
    margin-bottom: 10px;
    background-color: #fff;
  }
  .card {
    cursor: grab;
    background-color: #e7f1ff;
    text-align: center;
    transition: transform 0.2s ease;
  }
  .card.dragging {
    opacity: 0.5;
    transform: scale(1.05);
  }
  .dropzone {
    min-height: 50px;
    border: 2px dashed #aaa;
    border-radius: 8px;
    margin-top: 8px;
    padding: 6px;
  }
  .correct {
    background-color: #c6f6c6 !important;
  }
  .incorrect {
    background-color: #f6c6c6 !important;
  }
  button {
    margin-top: 20px;
    padding: 10px 16px;
    font-size: 16px;
  }
  .buttons {
    text-align: center;
    margin-top: 20px;
  }
</style>
</head>
<body>

<h1>🏦 Banking Vocabulary Card Sort</h1>
<p>Drag each vocabulary card to the matching sentence. When finished, click “Check Answers.”</p>

<div class="container">
  <div class="column" id="sentences">
    <div class="sentence" data-answer="ATM">
      1. To avoid frequent trips to the bank, many people use a(n) <strong>__________</strong> to withdraw cash or check their account balance.
      <div class="dropzone"></div>
    </div>
    <div class="sentence" data-answer="bank statement">
      2. A(n) <strong>__________</strong> shows all the transactions in your account and is typically sent to you once a month.
      <div class="dropzone"></div>
    </div>
    <div class="sentence" data-answer="interest">
      3. Your savings grow by earning <strong>__________</strong>, which is paid out as a percentage of your savings balance.
      <div class="dropzone"></div>
    </div>
    <div class="sentence" data-answer="debit card">
      4. A(n) <strong>__________</strong> is linked directly to your checking account and can be used to withdraw money or make purchases.
      <div class="dropzone"></div>
    </div>
    <div class="sentence" data-answer="direct deposit">
      5. Many employers offer <strong>__________</strong>, which electronically transfers your paycheck directly into your bank account.
      <div class="dropzone"></div>
    </div>
    <div class="sentence" data-answer="FDIC insurance">
      6. <strong>__________</strong> protects your deposits in the bank up to $250,000 in case the bank fails.
      <div class="dropzone"></div>
    </div>
    <div class="sentence" data-answer="maintenance fee">
      7. Some banks charge a(n) <strong>__________</strong> each month just to keep your checking or savings account open.
      <div class="dropzone"></div>
    </div>
    <div class="sentence" data-answer="minimum balance">
      8. Some financial institutions require you to maintain a(n) <strong>__________</strong> in your account to avoid being charged fees.
      <div class="dropzone"></div>
    </div>
    <div class="sentence" data-answer="mobile deposit">
      9. Using <strong>__________</strong> on your banking app allows you to deposit checks without visiting a branch.
      <div class="dropzone"></div>
    </div>
    <div class="sentence" data-answer="overdraft fee">
      10. To avoid a(n) <strong>__________</strong>, ensure you have enough funds in your account to cover all transactions.
      <div class="dropzone"></div>
    </div>
  </div>

  <div class="column" id="cards">
    <div class="card" draggable="true">ATM</div>
    <div class="card" draggable="true">bank statement</div>
    <div class="card" draggable="true">interest</div>
    <div class="card" draggable="true">debit card</div>
    <div class="card" draggable="true">direct deposit</div>
    <div class="card" draggable="true">FDIC insurance</div>
    <div class="card" draggable="true">maintenance fee</div>
    <div class="card" draggable="true">minimum balance</div>
    <div class="card" draggable="true">mobile deposit</div>
    <div class="card" draggable="true">overdraft fee</div>
  </div>
</div>

<div class="buttons">
  <button onclick="checkAnswers()">Check Answers</button>
  <button onclick="resetGame()">Reset</button>
</div>

<script>
  const cards = document.querySelectorAll('.card');
  const dropzones = document.querySelectorAll('.dropzone');
  const cardColumn = document.getElementById('cards');
  let draggedCard = null;

  cards.forEach(card => {
    card.addEventListener('dragstart', () => {
      draggedCard = card;
      card.classList.add('dragging');
    });
    card.addEventListener('dragend', () => {
      draggedCard.classList.remove('dragging');
      draggedCard = null;
    });
  });

  dropzones.forEach(zone => {
    zone.addEventListener('dragover', e => e.preventDefault());
    zone.addEventListener('drop', () => {
      if (draggedCard) {
        zone.innerHTML = '';
        zone.appendChild(draggedCard);
      }
    });
  });

  function checkAnswers() {
    document.querySelectorAll('.sentence').forEach(sentence => {
      const placed = sentence.querySelector('.dropzone .card');
      sentence.classList.remove('correct', 'incorrect');
      if (placed) {
        if (placed.textContent.trim() === sentence.dataset.answer.trim()) {
          sentence.classList.add('correct');
        } else {
          sentence.classList.add('incorrect');
        }
      }
    });
  }

  function resetGame() {
    // Clear all dropzones
    document.querySelectorAll('.dropzone').forEach(zone => {
      if (zone.firstChild) {
        cardColumn.appendChild(zone.firstChild);
      }
    });
    // Remove coloring
    document.querySelectorAll('.sentence').forEach(sentence => {
      sentence.classList.remove('correct', 'incorrect');
    });
  }
</script>
</body>
</html>
