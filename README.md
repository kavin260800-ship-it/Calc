# Ex.06 Design of a Standard Calculator
## Date:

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
* {
   margin: 0;
   padding: 0;
   box-sizing: border-box;
}
 
body {
   font-family: Arial, sans-serif;
   background: linear-gradient(135deg, #141e30, #243b55);
   min-height: 100vh;
   display: flex;
   justify-content: center;
   align-items: center;
}
 
.calculator {
   width: 330px;
   padding: 25px;
   background: #1e293b;
   border-radius: 20px;
   box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
}
 
h2 {
   text-align: center;
   color: white;
   margin-bottom: 20px;
}
 
.display {
   background: #0f172a;
   padding: 15px;
   border-radius: 10px;
   margin-bottom: 20px;
   min-height: 85px;
   text-align: right;
}
 
#previous {
   color: #94a3b8;
   font-size: 14px;
   min-height: 20px;
}
 
#result {
   width: 100%;
   border: none;
   outline: none;
   background: transparent;
   color: white;
   text-align: right;
   font-size: 30px;
   font-weight: bold;
}
 
.buttons {
   display: grid;
   grid-template-columns: repeat(4, 1fr);
   gap: 10px;
}
 
button {
   height: 55px;
   border: none;
   border-radius: 10px;
   background: #334155;
   color: white;
   font-size: 20px;
   cursor: pointer;
   transition: 0.2s;
}
 
button:hover {
   background: #475569;
   transform: scale(1.05);
}
 
.operator {
   background: #2563eb;
}
 
.operator:hover {
   background: #1d4ed8;
}
 
.clear {
   background: #dc2626;
}
 
.clear:hover {
   background: #b91c1c;
}
 
.delete {
   background: #d97706;
}
 
.delete:hover {
   background: #b45309;
}
 
.equal {
   background: #16a34a;
   grid-column: span 2;
}
 
.equal:hover {
   background: #15803d;
}
 
@media (max-width: 400px) {
   .calculator {
       width: 90%;
       padding: 18px;
   }
}
```

## OUTPUT:
![alt text](<Screenshot 2026-12-04 102348.png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
