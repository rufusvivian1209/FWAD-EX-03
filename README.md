Ex 03 - CRUD Web Application Development Using Django

AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

DESIGN STEPS

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

PROGRAM
models.py

from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)

    def __str__(self):
        return self.name
forms.py


from django import forms
from .models import Student

class StudentForm(forms.ModelForm):
    class Meta:
        model = Student
        fields = ['name', 'email']

views.py

from django.shortcuts import render, redirect, get_object_or_404
from .models import Student
from .forms import StudentForm

def home(request):
    students = Student.objects.all()
    form = StudentForm()
    return render(request, 'students/home.html',
                  {'students': students, 'form': form})


def add(request):
    if request.method == 'POST':
        form = StudentForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('home')
    return redirect('home')


def update(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        form = StudentForm(request.POST, instance=student)
        if form.is_valid():
            form.save()
            return redirect('home')

    form = StudentForm(instance=student)
    return render(request, 'students/student_form.html',
                  {'form': form, 'student': student})


def delete(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.delete()
        return redirect('home')

    return render(request, 'students/confirm_delete.html',
                  {'student': student})
urls.py

from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]

urls.py 

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('students.urls')),
]

settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'students',
]
home.html

<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>
</head>
<body>

<h1>Student Management System</h1>

<h2>Add Student</h2>

<form method="POST" action="{% url 'add' %}">
    {% csrf_token %}
    Name: {{ form.name }}
    <br><br>
    Email: {{ form.email }}
    <br><br>
    <button type="submit">Add Student</button>
</form>

<hr>

<h2>Student Records</h2>

<table border="1" cellpadding="10">
<tr>
    <th>ID</th>
    <th>Name</th>
    <th>Email</th>
    <th>Actions</th>
</tr>

{% for student in students %}
<tr>
    <td>{{ student.id }}</td>
    <td>{{ student.name }}</td>
    <td>{{ student.email }}</td>

    <td>
        <a href="{% url 'update' student.id %}">
            Update
        </a>

        <a href="{% url 'delete' student.id %}">
            Delete
        </a>
    </td>
</tr>
{% empty %}
<tr>
    <td colspan="4">No student records found.</td>
</tr>
{% endfor %}

</table>

</body>
</html>

student_form.html

<!DOCTYPE html>
<html>
<head>
    <title>Update Student</title>
</head>
<body>

<h2>Update Student Details</h2>

<form method="POST">
    {% csrf_token %}

    Name: {{ form.name }}
    <br><br>

    Email: {{ form.email }}
    <br><br>

    <button type="submit">Update Student</button>
</form>

<a href="/">Back to Home</a>

</body>
</html>

confirm_delete.html

<!DOCTYPE html>
<html>
<head>
    <title>Delete Student</title>
</head>
<body>

<h2>Delete Student</h2>

<p>Are you sure you want to delete
{{ student.name }}?</p>

<form method="POST">
    {% csrf_token %}
    <button type="submit">Confirm Delete</button>
</form>

<a href="/">Cancel</a>

</body>
</html>


OUTPUT
<img width="1672" height="941" alt="3ddcc5d4-0604-46f6-8e86-37f8ccd8c120" src="https://github.com/user-attachments/assets/76abd80c-6037-4ebd-afb3-41199b80f7aa" />


RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

