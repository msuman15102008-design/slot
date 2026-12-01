# Ex03 Time Table
## Date:30-11-2026
## Ref no:26018167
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
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>College Slot Timetable</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background: #f5f5f5;
        }

        h2 {
            text-align: center;
            color: #234d75;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
            text-align: center;
        }

        th {
            background-color: #234d75;
            color: white;
            padding: 12px;
            font-size: 18px;
        }

        td {
            border: 1px solid #ddd;
            padding: 12px;
            font-size: 17px;
        }

        tr:hover {
            background-color: #eef5fa;
        }

        td:first-child {
            font-weight: bold;
        }

        .python { background-color: #dceaf7; }
        .f wad { background-color: #e8e8e8; }
        .calculus { background-color: #e1f0e2; }
        .japanese { background-color: #fce8c8; }
        .ca { background-color: #e8e0f5; }
        .beee { background-color: #f5dfd8; }
        .cds { background-color: #e0edf0; }
    </style>
</head>

<body>

    <img src="/static/logo.png" height="100" width="540">
    <h2 style="text-align:center;">Slot Timetable   Suman.M (26018167)</h2>
    <table>
        <tr>
            <th>Day</th>
            <th>8:00–9:30</th>
            <th>9:45–11:15</th>
            <th>1:15–2:45</th>
            <th>3:00–4:30</th>
        </tr>

        <tr>
            <td>Monday</td>
            <td class="python">Python</td>
            <td>FWAD</td>
            <td></td>
            <td></td>
        </tr>

        <tr>
            <td>Tuesday</td>
            <td class="python">Python</td>
            <td class="ca">CA</td>
            <td></td>
            <td></td>
        </tr>

        <tr>
            <td>Wednesday</td>
            <td class="python">Python</td>
            <td></td>
            <td></td>
            <td class="calculus">Calculus</td>
        </tr>

        <tr>
            <td>Thursday</td>
            <td class="ca">CA</td>
            <td></td>
            <td class="japanese">Japanese</td>
            <td>FWAD</td>
        </tr>

        <tr>
            <td>Friday</td>
            <td></td>
            <td></td>
            <td class="japanese">Japanese</td>
            <td class="beee">BEEE</td>
        </tr>

        <tr>
            <td>Saturday</td>
            <td class="calculus">Calculus</td>
            <td class="cds">CDS</td>
            <td></td>
            <td>FWAD</td>
        </tr>
    </table>

</body>
</html>
<html>
<head>
    <title>Subject Details</title>
</head>
<body>

<table border="1" width="100%" cellspacing="2" cellpadding="5">

    <tr>
        <th>S. No.</th>
        <th>Subject Code</th>
        <th>Subject Name</th>
    </tr>

    <tr>
        <td align="center">1.</td>
        <td align="center">119EE305</td>
        <td>Basic Electrical,Electroins and Measurement Engineering (BEEE)</td>
    </tr>

    <tr>
        <td align="center">2.</td>
        <td align="center">19AI301</td>
        <td>Python Programming </td>
    </tr>     
    <tr>
        <td align="center">3.</td>
        <td align="center">19CS305</td>
        <td>Computer Architecture(CA)</td>
    </tr>     

    <tr>
        <td align="center">4.</td>
        <td align="center">19AI414</td>
        <td>Fundamental of Web Application and Development (FWAD)</td>
    </tr>

    <tr>
        <td align="center">5.</td>
        <td align="center">19GE624</td>
        <td>Japanese Language N5 Basic (JAPANESE)</td>
    </tr>

    <tr>
        <td align="center">6.</td>
        <td align="center">19MA201</td>
        <td>Calculus and Matrix Algebra (MAT)</td>
    </tr>
    <tr>
        <td align="center">7.</td>
        <td align="center">19EY708</td>
        <td>Career Development Skills(CDS)</td>
    </tr>

</table>

</body>
</html>
~~~
## OUTPUT
![alt text](<Screenshot 2026-12-01 104510.png>)
## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
