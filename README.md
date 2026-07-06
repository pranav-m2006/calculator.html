<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Calculator</title>
  <style>
    :root {
      font-family: Arial, sans-serif;
      background: #f3f4f6;
      color: #111827;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 24px;
    }

    .calculator {
      width: min(400px, 100%);
      background: white;
      border-radius: 24px;
      box-shadow: 0 20px 60px rgba(15, 23, 42, 0.18);
      padding: 24px;
    }

    .display {
      width: 100%;
      background: #111827;
      color: #f9fafb;
      border-radius: 18px;
      padding: 24px 18px;
      font-size: 2rem;
      text-align: right;
      box-sizing: border-box;
      margin-bottom: 18px;
      min-height: 90px;
      word-wrap: break-word;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    button {
      border: none;
      border-radius: 16px;
      padding: 22px 0;
      font-size: 1.15rem;
      cursor: pointer;
      transition: transform 0.15s ease, background 0.15s ease;
      box-shadow: 0 8px 18px rgba(15, 23, 42, 0.12);
    }

    button:hover {
      transform: translateY(-1px);
    }

    .button-operator {
      background: #2563eb;
      color: white;
    }

    .button-digit {
      background: #e5e7eb;
      color: #111827;
    }

    .button-function {
      background: #f3f4f6;
      color: #111827;
    }

    .button-equal {
      background: #10b981;
      color: white;
      grid-column: span 2;
    }

    .button-zero {
      grid-column: span 2;
    }
  </style>
</head>
<body>
  <div class="calculator">
    <div id="display" class="display">0</div>
    <div class="buttons">
      <button class="button-function" data-action="clear">AC</button>
      <button class="button-function" data-action="plus-minus">±</button>
      <button class="button-function" data-action="percent">%</button>
      <button class="button-operator" data-action="operator">÷</button>

      <button class="button-digit">7</button>
      <button class="button-digit">8</button>
      <button class="button-digit">9</button>
      <button class="button-operator" data-action="operator">×</button>

      <button class="button-digit">4</button>
      <button class="button-digit">5</button>
      <button class="button-digit">6</button>
      <button class="button-operator" data-action="operator">−</button>

      <button class="button-digit">1</button>
      <button class="button-digit">2</button>
      <button class="button-digit">3</button>
      <button class="button-operator" data-action="operator">+</button>

      <button class="button-digit button-zero">0</button>
      <button class="button-digit">.</button>
      <button class="button-equal" data-action="calculate">=</button>
    </div>
  </div>

  <script>
    const display = document.getElementById('display');
    let currentValue = '0';
    let previousValue = null;
    let operator = null;
    let waitingForNewValue = false;

    function updateDisplay() {
      display.textContent = currentValue;
    }

    function inputDigit(digit) {
      if (waitingForNewValue) {
        currentValue = digit;
        waitingForNewValue = false;
      } else {
        currentValue = currentValue === '0' ? digit : currentValue + digit;
      }
      updateDisplay();
    }

    function inputDecimal() {
      if (waitingForNewValue) {
        currentValue = '0.';
        waitingForNewValue = false;
      } else if (!currentValue.includes('.')) {
        currentValue += '.';
      }
      updateDisplay();
    }

    function clearAll() {
      currentValue = '0';
      previousValue = null;
      operator = null;
      waitingForNewValue = false;
      updateDisplay();
    }

    function toggleSign() {
      currentValue = currentValue.startsWith('-') ? currentValue.slice(1) : '-' + currentValue;
      updateDisplay();
    }

    function percentValue() {
      currentValue = String(parseFloat(currentValue) / 100);
      updateDisplay();
    }

    function handleOperator(nextOperator) {
      const inputValue = parseFloat(currentValue);

      if (operator && waitingForNewValue) {
        operator = nextOperator;
        return;
      }

      if (previousValue === null) {
        previousValue = inputValue;
      } else if (operator) {
        const result = calculate(previousValue, inputValue, operator);
        currentValue = String(result);
        previousValue = result;
        updateDisplay();
      }

      operator = nextOperator;
      waitingForNewValue = true;
    }

    function calculate(first, second, op) {
      switch (op) {
        case '+':
          return first + second;
        case '−':
          return first - second;
        case '×':
          return first * second;
        case '÷':
          return second === 0 ? 'Error' : first / second;
      }
      return second;
    }

    function handleButtonClick(event) {
      const target = event.target;
      if (!target.matches('button')) return;

      const action = target.dataset.action;
      const buttonContent = target.textContent;

      if (!action) {
        if (buttonContent === '.') {
          inputDecimal();
        } else {
          inputDigit(buttonContent);
        }
        return;
      }

      switch (action) {
        case 'clear':
          clearAll();
          break;
        case 'plus-minus':
          toggleSign();
          break;
        case 'percent':
          percentValue();
          break;
        case 'operator':
          handleOperator(buttonContent);
          break;
        case 'calculate':
          if (operator && previousValue !== null) {
            currentValue = String(calculate(previousValue, parseFloat(currentValue), operator));
            operator = null;
            previousValue = null;
            waitingForNewValue = true;
            updateDisplay();
          }
          break;
      }
    }

    document.querySelector('.buttons').addEventListener('click', handleButtonClick);
    updateDisplay();
  </script>
</body>
</html>
