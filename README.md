# Ex:2 Time Table
# Date: 12.10.2026
# Name: K.SriSaran Karthik
# Reg No: 212224230275

# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```

<!DOCTYPE html>
<html>
<head>
    <title>Slot Timetable</title>

    <style>
        body {
            background-image: url('bg.jpg');
            background-size: cover;
            font-family: Arial, sans-serif;
        }

        table {
            border-collapse: collapse;
            margin: auto;
            background-color: rgba(255,255,255,0.9);
        }

        th, td {
            padding: 10px;
            text-align: center;
            border: 2px solid #333;
        }

        th {
            background-color: #ffcc00;
        }

        .time {
            background-color: #ff9933;
            font-weight: bold;
        }

        .mentor {
            background-color: #d9ead3;
            font-weight: bold;
        }

        .lunch {
            background-color: #fce5cd;
            font-weight: bold;
        }

        .free {
            background-color: #d9eaf7;
            font-weight: bold;
        }

        .subject {
            background-color: rgba(255,255,255,0.9);
        }

        caption {
            font-size: 20px;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .logo {
            display: block;
            margin: auto;
        }
    </style>
</head>

<body>

    <img src="logo.png" height="100" width="540" class="logo">

    <br>

    <table width="1200">
        <caption>
            SLOT TIME TABLE - K.SRISARAN KARTHIK (212224230275)
        </caption>

        <tr>
            <th>Day/Time</th>
            <th>8:00-9:29</th>
            <th>9:45-11:15</th>
            <th>11:30-12:15</th>
            <th>12:15-1:15</th>
            <th>1:15-2:45</th>
            <th>3:00-4:29</th>
        </tr>

        <tr>
            <td class="time">Monday</td>
            <td class="free">FREE</td>
            <td class="subject">WEB</td>
            <td class="mentor">Mentor Meet</td>
            <td class="lunch" rowspan="6">LUNCH</td>
            <td class="subject">CN</td>
            <td class="free">FREE</td>
        </tr>

        <tr>
            <td class="time">Tuesday</td>
            <td class="free">FREE</td>
            <td class="subject">WEB</td>
            <td class="mentor">Mentor Meet</td>
            <td class="subject">WEB</td>
            <td class="free">FREE</td>
        </tr>

        <tr>
            <td class="time">Wednesday</td>
            <td class="free">FREE</td>
            <td class="subject">CN</td>
            <td class="mentor">Mentor Meet</td>
            <td class="subject">ML</td>
            <td class="free">FREE</td>
        </tr>

        <tr>
            <td class="time">Thursday</td>
            <td class="free">FREE</td>
            <td class="free">FREE</td>
            <td class="mentor">Mentor Meet</td>
            <td class="subject">ML</td>
            <td class="free">FREE</td>
        </tr>

        <tr>
            <td class="time">Friday</td>
            <td class="free">FREE</td>
            <td class="subject">CN</td>
            <td class="mentor">Mentor Meet</td>
            <td class="free">FREE</td>
            <td class="free">FREE</td>
        </tr>

        <tr>
            <td class="time">Saturday</td>
            <td class="subject">WEB</td>
            <td class="subject">CN</td>
            <td class="mentor">Mentor Meet</td>
            <td class="free">FREE</td>
            <td class="free">FREE</td>
        </tr>
    </table>

    <br><br>

    <table width="700">
        <caption>SUBJECT DETAILS</caption>

        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1</td>
            <td>19CS406</td>
            <td>Computer Networks (CN)</td>
        </tr>

        <tr>
            <td>2</td>
            <td>19AI410</td>
            <td>Machine Learning (ML)</td>
        </tr>

        <tr>
            <td>3</td>
            <td>19AI414</td>
            <td>Fundamentals of Network Administration (FNAD)</td>
        </tr>
    </table>

</body>
</html>


```
# OUTPUT
![alt text](time_table/fwadexp2ss1.png)
![alt text](time_table/fwadexp2ss2.png)

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.