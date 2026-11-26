# Ex.No:06 JavaScript Calculator

## Date: 23/11/2026

## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM

new.html

```
<!doctype html>
<html>
  <head>
    <title>SIMPLE CALCULATOR</title>
    <style>
      body {
        background-color: #f2f2f2;
        font-family: Arial, sans-serif;
      }
      .cal {
        width: 280px;
        margin: 80px auto;
        padding: 20px;
        box-sizing: border-box;
        border: #333 1.5px solid;
        background-color: #fff;
        border-radius: 10px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
      }
      h1 {
        text-align: center;
        font-size: 22px;
        margin: 0 0 20px 0;
      }
      .result {
        width: 100%;
        height: 55px;
        box-sizing: border-box;
        margin-bottom: 15px;
        padding: 0 10px;
        font-size: 24px;
        text-align: right;
        background-color: #f9f9f9;
        border-radius: 5px;
        border: #333 1px solid;
      }
      .buttons {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 10px;
      }
      .buttons input {
        height: 50px;
        font-size: 18px;
        border-radius: 5px;
        background-color: #e9e9e9;
        border: #333 1px solid;
        cursor: pointer;
      }
      .buttons input:hover {
        background-color: #d0d0d0;
      }
      .buttons .op {
        background-color: #ff9800;
        color: white;
      }
      .buttons .op:hover {
        background-color: #e68900;
      }
      .buttons .del {
        background-color: #ffc107;
      }
      .buttons .clear {
        background-color: #f44336;
        color: white;
        grid-column: span 2;
      }
      .buttons .equal {
        background-color: #45a049;
        color: white;
        grid-column: span 2;
      }
    </style>
  </head>
  <body>
    <div class="cal">
      <h1>SIMPLE CALCULATOR</h1>
      <input type="text" class="result" id="result" readonly />

      <div class="buttons">
        <input type="button" value="7" onclick="result.value += '7'" />
        <input type="button" value="8" onclick="result.value += '8'" />
        <input type="button" value="9" onclick="result.value += '9'" />
        <input
          type="button"
          class="op"
          value="÷"
          onclick="result.value += '/'"
        />

        <input type="button" value="4" onclick="result.value += '4'" />
        <input type="button" value="5" onclick="result.value += '5'" />
        <input type="button" value="6" onclick="result.value += '6'" />
        <input
          type="button"
          class="op"
          value="×"
          onclick="result.value += '*'"
        />

        <input type="button" value="1" onclick="result.value += '1'" />
        <input type="button" value="2" onclick="result.value += '2'" />
        <input type="button" value="3" onclick="result.value += '3'" />
        <input
          type="button"
          class="op"
          value="-"
          onclick="result.value += '-'"
        />

        <input type="button" value="0" onclick="result.value += '0'" />
        <input type="button" value="." onclick="result.value += '.'" />
        <input
          type="button"
          class="del"
          value="DEL"
          onclick="result.value = result.value.slice(0, -1)"
        />
        <input
          type="button"
          class="op"
          value="+"
          onclick="result.value += '+'"
        />

        <input
          type="button"
          class="clear"
          value="C"
          onclick="result.value = ''"
        />
        <input type="button" class="equal" value="=" onclick="calculate()" />
      </div>
    </div>

    <script>
      function calculate() {
        const screen = document.getElementById("result");
        try {
          const answer = eval(screen.value);
          if (answer === Infinity || answer === -Infinity || isNaN(answer)) {
            screen.value = "Error";
          } else {
            screen.value = answer;
          }
        } catch (e) {
          screen.value = "Error";
        }
      }
    </script>

  </body>
</html>
```

## OUTPUT

Simple Calculator:
![Simple Calculator](<EXPERIMENT - 6/Screenshot 2026-11-26 201911.png>)
Sample output and hover effect on C:
![Sample output](<EXPERIMENT - 6/Screenshot 2026-11-26 201928.png>)
Result of Sample output:
![Result](<EXPERIMENT - 6/Screenshot 2026-11-26 201942.png>)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
