# Ex09 Event Registration Web Application
## Date: 2/12/2026
## Reference num : 26018941 

## AIM:
To design, develop and deploy a web application for event registration.


### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event Registration</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #eef2f7;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #1e3a8a;
            color: white;
            text-align: center;
            padding: 25px 15px;
        }

        header h1 {
            margin: 0;
            font-size: 28px;
        }

        header p {
            margin: 8px 0 0;
            font-size: 15px;
            color: #dbeafe;
        }

        .container {
            max-width: 500px;
            background-color: white;
            margin: 30px auto;
            padding: 25px 30px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }

        h2 {
            text-align: center;
            color: #1e3a8a;
            margin-top: 0;
        }

        label {
            display: block;
            margin-top: 14px;
            margin-bottom: 5px;
            font-weight: bold;
            color: #333;
            font-size: 14px;
        }

        input, select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 14px;
            box-sizing: border-box;
        }

        input:focus, select:focus {
            border-color: #2563eb;
            outline: none;
        }

        button {
            width: 100%;
            margin-top: 20px;
            padding: 12px;
            background-color: #2563eb;
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
        }

        button:hover {
            background-color: #1d4ed8;
        }

        #successMessage {
            display: none;
            margin-top: 18px;
            padding: 12px;
            background-color: #dcfce7;
            color: #166534;
            border: 1px solid #86efac;
            border-radius: 6px;
            text-align: center;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 15px;
            background-color: #1e293b;
            color: white;
            margin-top: 30px;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <header>
        <h1>TechFest 2026</h1>
        <p>Annual Technical Symposium | Event Registration</p>
    </header>

    <div class="container">
        <h2>Register Now</h2>

        <form id="registrationForm">
            <label for="name">Full Name</label>
            <input type="text" id="name" placeholder="Enter your full name" required>

            <label for="regNo">Register Number</label>
            <input type="text" id="regNo" placeholder="Enter your register number" required>

            <label for="email">Email Address</label>
            <input type="email" id="email" placeholder="Enter your email" required>

            <label for="phone">Phone Number</label>
            <input type="tel" id="phone" placeholder="Enter your 10-digit mobile number" required>

            <label for="department">Department</label>
            <select id="department" required>
                <option value="">-- Select Department --</option>
                <option value="CSE">CSE</option>
                <option value="AI & DS">AI & DS</option>
                <option value="IT">IT</option>
                <option value="ECE">ECE</option>
                <option value="EEE">EEE</option>
                <option value="MECH">Mechanical</option>
            </select>

            <label for="event">Select Event</label>
            <select id="event" required>
                <option value="">-- Choose an Event --</option>
                <option value="Web Design">Web Design</option>
                <option value="Coding Hackathon">Coding Hackathon</option>
                <option value="Paper Presentation">Paper Presentation</option>
                <option value="Technical Quiz">Technical Quiz</option>
                <option value="Photography Contest">Photography Contest</option>
            </select>

            <button type="submit">Submit Registration</button>
        </form>

        <div id="successMessage"></div>
    </div>

    <footer>
        Designed by Bharath R
    </footer>

    <script>
        let form = document.getElementById("registrationForm");
        let message = document.getElementById("successMessage");

        form.addEventListener("submit", function(e) {
            e.preventDefault();

            let studentName = document.getElementById("name").value;
            let selectedEvent = document.getElementById("event").value;

            message.innerText = "Thank you, " + studentName + "! You have successfully registered for " + selectedEvent + ".";
            message.style.display = "block";

            form.reset();
        });
    </script>

</body>
</html>


```


## OUTPUT:
![alt text](image.png)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
