# Ex04 Time Table
# Date:4.12.2026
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
<html>
<head>
    <title>TIME TABLE</title>
    <style>
        *{
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body{
            font-family: Arial, Helvetica, sans-serif;
            background: linear-gradient(135deg,#eaf1f8,#dce6f1);
            min-height: 100vh;
        }
        header{
            background: #092c52;
            color: white;
            padding: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 20px;
            border-bottom: 5px solid #d4a63c;
        }
        header img {
            width: 85px;
            height: 85px;
            object-fit: contain;
            background: white;
            padding: 5px;
            border-radius: 10px;
        }

        header h1 {
            font-size: 25px;
        }
        
        header p {
            color: #f5c75e;
            margin-top: 8px;
            font-size: 13px;
        }
        
        .container {
            width: 95%;
            max-width: 1200px;
            margin: 40px auto;
        }
        .heading {
            text-align: center;
            margin-bottom: 30px;
        }
        
        .heading h2 {
            color: #092c52;
            font-size: 30px;
        }
        
        .heading p {
            color: #64748b;
            margin-top: 10px;
        }


        .table-box {
            background: white;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.1);
            overflow-x: auto;
        }


        table {
            width: 100%;
            min-width: 850px;
            border-collapse: collapse;
            text-align: center;
        }


        th {
            background: #092c52;
            color: white;
            padding: 18px 10px;
            font-size: 14px;
        }


        td {
            padding: 18px 10px;
            border: 1px solid #dce3ec;
            font-size: 14px;
        }
        
        tr:nth-child(even) {
            background: #f3f7fc;
        }


        tr:hover {
            background: #e3efff;
        }

        .day {
            background: #dce9f8;
            color: #092c52;
            font-weight: bold;
        }


        .break {
            background: #fff0c9;
            color: #986500;
            font-weight: bold;
            letter-spacing: 3px;
        }


        .no-class {
            color: #94a3b8;
            font-style: italic;
        }



        footer {
            text-align: center;
            padding: 25px;
            color: #64748b;
            font-size: 13px;
        }



        @media(max-width: 600px) {
            header h1 {
                font-size: 17px;
            }
            header img {
                width: 60px;
                height: 60px;
            }
            .heading h2 {
                font-size: 23px;
            }
        }
    </style>
</head>
<body>
    <img src="d:\photo\saveethalogo.jpg" style="height: 80px;", style="width: auto;">
    <img src="D:\photo\SEC3.jpg" style="height: 80px;", style="width: auto;",align="center">
    <table border="1">
        <tr>
            <th>Days</th>
            <th>8.00 AM - 9.29 AM</th>
            <th>9.45 AM - 11.14 AM</th>
            <th>11.15 AM - 1.14 PM</th>
            <th>1.15 PM - 2.44 PM</th>
            <th>3.00 PM - 4.29 PM</th>
        </tr>
        <tr>
            <td>MONDAY</td>
            <td>Fundamentals of web application</td>
            <td>python</td>
            <td rowspan="6" align="center">B<br>R<br>E<br>A<br>K</td>
            <td>No class</td>
            <td>CA</td>
        </tr>
        <tr>
            <td>TUESDAY</td>
            <td>Fundamentals of web application</td>
            <td>No class</td>
            <td>Calculus and matrix</td>
            <td>No class</td>
        </tr>
        <tr>
            <td>WEDNESDAY</td>
            <td>Calculus and matrix</td>
            <td>No class</td>
            <td>No class</td>
            <td>CA</td>
        </tr>
        <tr>
            <td>THURSDAY</td>
            <td>Python</td>
            <td>Japanese</td>
            <td>EDM</td>
            <td>No class</td>
        </tr>
        <tr>
            <td>FRIDAY</td>
            <td>Python</td>
            <td>No class</td>
            <td>No class</td>
            <td>No class</td>
        </tr>
        <tr>
            <td>SATURDAY</td>
            <td>No class</td>
            <td>EDM</td>
            <td>Fundamentals of web application</td>
            <td>Japanese</td>
        </tr>
    </table>
    <footer>
        Designed By B.AKHILKUMAR
    </footer>
</body>
</html>
```
# OUTPUT
![alt text](<Screenshot 2026-12-07 082027.png>)
# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.




