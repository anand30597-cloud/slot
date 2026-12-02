# Ex03 Time Table
## Date:02/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
        }

        table {
            margin: auto;
            border-collapse: collapse;
            width: 90%;
        }

        th, td {
            border: 2px solid black;
            padding: 12px;
            text-align: center;
        }

        th {
            background-color: yellow;
        }

        td {
            background-color: cyan;
        }

        .time {
            background-color: yellow;
        }

        .free {
            background-color: lightgray;
        }

        .lunch {
            background-color: orange;
        }

        .subjects {
            background-color: white;
        }
    </style>
</head>

<body>

    <center>
        <img src="/static/logo.png" height="100" width="300">
    </center>

    <br>

    <h2>SAVEETHA ENGINEERING COLLEGE</h2>

    <h3>SLOT TIME TABLE</h3>

    <h3>ANAND C (26018110)</h3>

    <table>
        <tr>
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr>
            <th class="time">8-9:30</th>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
            <td>CYBER LAW</td>
            <td class="free">FREE SLOT</td>
            <td>SOFTWARE ENG.</td>
            <td>PYTHON</td>
        </tr>

        <tr>
            <th class="time">9:45-11:15</th>
            <td class="free">FREE SLOT</td>
            <td>SOFTWARE ENG.</td>
            <td class="free">FREE SLOT</td>
            <td>PYTHON</td>
            <td class="free">FREE SLOT</td>
            <td>CAREER SKILLS</td>
        </tr>

        <tr>
            <th class="time">11:15-1:15</th>
            <td class="lunch" colspan="6">LUNCH</td>
        </tr>

        <tr>
            <th class="time">1:15-2:45</th>
            <td class="free">FREE SLOT</td>
            <td>CYBER LAW</td>
            <td>MENTOR MEET</td>
            <td>FWAD</td>
            <td class="free">FREE SLOT</td>
            <td>FWAD</td>
        </tr>

        <tr>
            <th class="time">3-4:30</th>
            <td>FWAD</td>
            <td>PYTHON</td>
            <td>MECHANICS</td>
            <td>MECHANICS</td>
            <td>DESIGN & MODEL</td>
            <td>DESIGN & MODEL</td>
        </tr>
    </table>

    <br>

    <h3>SUBJECT DETAILS</h3>

    <table>
        <tr>
            <th>S.No</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td class="subjects">1</td>
            <td class="subjects">19AI302</td>
            <td class="subjects">Engineering Design and Modelling</td>
        </tr>

        <tr>
            <td class="subjects">2</td>
            <td class="subjects">19EY708</td>
            <td class="subjects">Career Development Skills</td>
        </tr>

        <tr>
            <td class="subjects">3</td>
            <td class="subjects">19AI303</td>
            <td class="subjects">Engineering Mechanics and Product Development</td>
        </tr>

        <tr>
            <td class="subjects">4</td>
            <td class="subjects">19CS418</td>
            <td class="subjects">Cyber Law and Compliance</td>
        </tr>

        <tr>
            <td class="subjects">5</td>
            <td class="subjects">19AI414</td>
            <td class="subjects">Fundamentals of Web Application Development</td>
        </tr>

        <tr>
            <td class="subjects">6</td>
            <td class="subjects">19AI301</td>
            <td class="subjects">Python Programming</td>
        </tr>

        <tr>
            <td class="subjects">7</td>
            <td class="subjects">19CS408</td>
            <td class="subjects">Software Engineering</td>
        </tr>
    </table>

</body>
</html>
```

## OUTPUT
![alt text](<Screenshot (15).png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
