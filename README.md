# Ex.06 Design of a Standard Calculator
## Date:12/12/26

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :

```
calc html

<html>
    <head>
        <title>My Calculator</title>
        <link rel="stylesheet" href="calculator.css">
    </head>
    <body>
        <h1 align="center">NANDAGOPAL K K (26017428)</h1>
        <div class="box">
            <input type="text" id="screen" disabled>
            <br>
            <button onclick="addNumber('7')">7</button>
            <button onclick="addNumber('8')">8</button>
            <button onclick="addNumber('9')">9</button>
            <button class="op" onclick="addOperator('/')">/</button>
            <br>
            <button onclick="addNumber('4')">4</button>
            <button onclick="addNumber('5')">5</button>
            <button onclick="addNumber('6')">6</button>
            <button class="op" onclick="addOperator('*')">*</button>
            <br>
            <button onclick="addNumber('1')">1</button>
            <button onclick="addNumber('2')">2</button>
            <button onclick="addNumber('3')">3</button>
            <button class="op" onclick="addOperator('-')">-</button>
            <br>
            <button class="clear" onclick="clearAll()">AC</button>
            <button onclick="addNumber('0')">0</button>
            <button class="equal" onclick="getResult()">=</button>
            <button class="op" onclick="addOperator('+')">+</button>
        </div>
        <script>
            function addNumber(n)
            {
                document.getElementById("screen").value += n;
            }
            function addOperator(o)
            {
                document.getElementById("screen").value += o;
            }
            function clearAll()
            {
                document.getElementById("screen").value = "";
            }
            function getResult()
            {
                document.getElementById("screen").value = eval(document.getElementById("screen").value);
            }
        </script>
    </body>
</html>

calculator css


body {
    margin: 0;
    padding: 0;
    text-align: center;
    background-color: lavender;
    font-family: Arial;
}

h1 {
    color: indigo;
    font-size: 36px;
    margin-top: 40px;
    margin-bottom: 20px;
}

.box {
    background-color: darkslategray;
    width: 310px;
    margin: 40px auto;
    padding: 25px 20px;
    border-radius: 15px;
    border: 4px solid indigo;
}

#screen {
    width: 270px;
    height: 55px;
    margin-bottom: 20px;
    border-radius: 8px;
    background-color: ivory;
    color: black;
    padding: 5px;
    font-size: 26px;
    text-align: right;
}

button {
    width: 60px;
    height: 55px;
    margin: 4px;
    font-size: 24px;
    font-weight: bold;
    color: darkslategray;
    background-color: lightcyan;
    border-radius: 8px;
}

.op {
    background-color: orange;
    color: white;
}

.clear {
    background-color: tomato;
    color: white;
}

.equal {
    background-color: seagreen;
    color: white;
}


```
## OUTPUT:

![alt text](<Screenshot (88).png>)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
