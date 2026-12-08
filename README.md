# Ex.06 Book Front Cover Page Design
## Date:08/12/2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    roll_no = models.CharField(max_length=20)
    email = models.EmailField()
    course = models.CharField(max_length=100)
    age = models.IntegerField()

    def __str__(self):
        return self.name

      from django.contrib import admin
from .models import Student

admin.site.register(Student)
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

def home(request):
    students = Student.objects.all()
    return render(request, 'students/home.html',
                  {'students': students})

def add_student(request):
    if request.method == 'POST':
        Student.objects.create(
            name=request.POST['name'],
            roll_no=request.POST['roll_no'],
            email=request.POST['email'],
            course=request.POST['course'],
            age=request.POST['age']
        )
        return redirect('home')

    return render(request, 'students/add.html')

def edit_student(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.name = request.POST['name']
        student.roll_no = request.POST['roll_no']
        student.email = request.POST['email']
        student.course = request.POST['course']
        student.age = request.POST['age']
        student.save()

        return redirect('home')

    return render(request, 'students/edit.html',
                  {'student': student})

def delete_student(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.delete()

    return redirect('home')
    from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add_student, name='add_student'),
    path('edit/<int:id>/', views.edit_student, name='edit_student'),
    path('delete/<int:id>/', views.delete_student, name='delete_student'),
]
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('students.urls')),
]
<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>
    <style>
        body {
            font-family: Arial;
            background: #f2f2f2;
            padding: 30px;
        }

        h1 {
            text-align: center;
            color: darkblue;
        }

        table {
            width: 100%;
            background: white;
            border-collapse: collapse;
        }

        th, td {
            border: 1px solid black;
            padding: 12px;
            text-align: center;
        }

        th {
            background: lightblue;
        }

        a {
            text-decoration: none;
            color: blue;
        }

        .add {
            display: inline-block;
            margin-bottom: 15px;
        }
    </style>
</head>
<body>

<h1>Student Management System</h1>

<a class="add" href="{% url 'add_student' %}">Add New Student</a>

<table>
    <tr>
        <th>Name</th>
        <th>Roll Number</th>
        <th>Email</th>
        <th>Course</th>
        <th>Age</th>
        <th>Actions</th>
    </tr>

    {% for student in students %}
    <tr>
        <td>{{ student.name }}</td>
        <td>{{ student.roll_no }}</td>
        <td>{{ student.email }}</td>
        <td>{{ student.course }}</td>
        <td>{{ student.age }}</td>
        <td>
            <a href="{% url 'edit_student' student.id %}">Edit</a>

            <form method="POST"
                  action="{% url 'delete_student' student.id %}">
                {% csrf_token %}
                <button type="submit">Delete</button>
            </form>
        </td>
    </tr>
    {% empty %}
    <tr>
        <td colspan="6">No students found.</td>
    </tr>
    {% endfor %}
</table>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <title>Add Student</title>
</head>
<body>

<h1>Add Student Details</h1>

<form method="POST">
    {% csrf_token %}

    Name: <input type="text" name="name" required><br><br>
    Roll Number: <input type="text" name="roll_no" required><br><br>
    Email: <input type="email" name="email" required><br><br>
    Course: <input type="text" name="course" required><br><br>
    Age: <input type="number" name="age" required><br><br>

    <button type="submit">Save Student</button>
</form>

<a href="{% url 'home' %}">Back</a>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <title>Edit Student</title>
</head>
<body>

<h1>Edit Student Details</h1>

<form method="POST">
    {% csrf_token %}

    Name:
    <input type="text" name="name" value="{{ student.name }}" required><br><br>

    Roll Number:
    <input type="text" name="roll_no" value="{{ student.roll_no }}" required><br><br>

    Email:
    <input type="email" name="email" value="{{ student.email }}" required><br><br>

    Course:
    <input type="text" name="course" value="{{ student.course }}" required><br><br>

    Age:
    <input type="number" name="age" value="{{ student.age }}" required><br><br>

    <button type="submit">Update Student</button>
</form>

<a href="{% url 'home' %}">Back</a>

</body>
</html>
python manage.py makemigrations
python manage.py migrate
python manage.py runserver


## OUTPUT:
<img width="1917" height="1061" alt="Screenshot 2026-12-08 191709" src="https://github.com/user-attachments/assets/b7ca312b-014b-43e7-973b-e7abb4c01b63" />



## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
