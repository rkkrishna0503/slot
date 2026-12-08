# Ex02 Time Table
## Date:08/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
django-admin startproject TimeTable
cd TimeTable
python manage.py startapp schedule
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'schedule',
]
<!DOCTYPE html>
<html>
<head>
    <title>Student Slot Time Table</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background-color: #f2f2f2;
        }

        h1 {
            color: darkblue;
        }

        table {
            width: 90%;
            margin: auto;
            border-collapse: collapse;
            background-color: white;
        }

        th, td {
            border: 1px solid black;
            padding: 15px;
        }

        th {
            background-color: lightblue;
        }

        td {
            text-align: center;
        }
    </style>
</head>

<body>

    <h1>STUDENT SLOT TIME TABLE</h1>

    <table>
        <tr>
            <th>Day</th>
            <th>9-10 AM</th>
            <th>10-11 AM</th>
            <th>11-12 PM</th>
            <th>12-1 PM</th>
            <th>1-2 PM</th>
            <th>2-3 PM</th>
        </tr>

        <tr>
            <th>Monday</th>
            <td>Maths</td>
            <td>Python</td>
            <td>English</td>
            <td>Break</td>
            <td>Physics</td>
            <td>Lab</td>
        </tr>

        <tr>
            <th>Tuesday</th>
            <td>Physics</td>
            <td>Maths</td>
            <td>Python</td>
            <td>Break</td>
            <td>English</td>
            <td>Lab</td>
        </tr>

        <tr>
            <th>Wednesday</th>
            <td>Python</td>
            <td>English</td>
            <td>Maths</td>
            <td>Break</td>
            <td>Physics</td>
            <td>Library</td>
        </tr>

        <tr>
            <th>Thursday</th>
            <td>Maths</td>
            <td>Physics</td>
            <td>Python</td>
            <td>Break</td>
            <td>Lab</td>
            <td>English</td>
        </tr>

        <tr>
            <th>Friday</th>
            <td>English</td>
            <td>Python</td>
            <td>Physics</td>
            <td>Break</td>
            <td>Maths</td>
            <td>Lab</td>
        </tr>
    </table>

</body>
</html>
from django.shortcuts import render

def timetable(request):
    return render(request, 'timetable.html')
    from django.urls import path
from . import views

urlpatterns = [
    path('', views.timetable, name='timetable'),
]
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('schedule.urls')),
]
python manage.py runserver
http://127.0.0.1:8000/

## OUTPUT
<img width="1389" height="590" alt="Matplotlib Chart (1)" src="https://github.com/user-attachments/assets/62a49224-156a-49ea-8754-e4f8b9395d64" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
