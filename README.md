# Ex.No:06 JavaScript Calculator
## Date:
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
```

<html>
<head>
    <title>CALCULATOR</title>

    <style>
        .calc {
            height: 520px;
            width: 330px;
            border: 4px solid rgb(85, 4, 74);
            background-color: plum;
            border-radius: 25px;
            text-align: center;
            padding-top: 15px;
            box-shadow: 5px 5px 15px gray;
        }

        h1 {
            font-size: 23px;
            color: purple;
        }

        .row {
            height: 50px;
            width: 280px;
            font-size: 25px;
            margin-bottom: 25px;
            text-align: right;
            border: 3px solid purple;
            border-radius: 10px;
        }

        .calculate {
            display: flex;
            justify-content: center;
        }

        .calculate input {
            height: 60px;
            width: 60px;
            border: 3px solid purple;
            background-color: lavender;
            color: purple;
            font-size: 22px;
            margin: 6px;
            border-radius: 12px;
        }

        input[value="C"] {
            background-color: rgb(220, 14, 14);
            color: white;
        }

        input[value="="] {
            background-color: darkgreen;
            color: white;
        }

        body {
            background-color: lavender;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 750px;
        }
    </style>
</head>

<body>
    <div class="calc">

        <h1>SIMPLE CALCULATOR</h1>

        <input class="row" id="cal">

        <div class="calculate">
            <input type="button" value="1" onclick="cal.value+='1'">
            <input type="button" value="2" onclick="cal.value+='2'">
            <input type="button" value="3" onclick="cal.value+='3'">
            <input type="button" value="+" onclick="cal.value+='+'">
        </div>

        <div class="calculate">
            <input type="button" value="4" onclick="cal.value+='4'">
            <input type="button" value="5" onclick="cal.value+='5'">
            <input type="button" value="6" onclick="cal.value+='6'">
            <input type="button" value="-" onclick="cal.value+='-'">
        </div>

        <div class="calculate">
            <input type="button" value="7" onclick="cal.value+='7'">
            <input type="button" value="8" onclick="cal.value+='8'">
            <input type="button" value="9" onclick="cal.value+='9'">
            <input type="button" value="*" onclick="cal.value+='*'">
        </div>

        <div class="calculate">
            <input type="button" value="0" onclick="cal.value+='0'">
            <input type="button" value="=" onclick="cal.value=eval(cal.value)">
            <input type="button" value="C" onclick="cal.value=''">
            <input type="button" value="/" onclick="cal.value+='/'">
        </div>

    </div>
</body>
</html>
```


## OUTPUT
<img width="1896" height="1031" alt="image" src="https://github.com/user-attachments/assets/2e808143-6332-446d-a97c-0b910ab1d5f8" />
<img width="1227" height="347" alt="image" src="https://github.com/user-attachments/assets/c2ceebd9-1bfd-41c4-ad33-c3048dbfca1a" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
