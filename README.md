# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
```
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "studentapp",
]

from django.db import models


class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name
from django.urls import path
from . import views

urlpatterns = [
    path("", views.home, name="home"),
    path("add/", views.add, name="add"),
    path("update/<int:id>/", views.update, name="update"),
    path("delete/<int:id>/", views.delete, name="delete"),
]
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student


# READ - show all students
def home(request):
    students = Student.objects.all()
    return render(request, "studentapp/home.html", {"students": students})


# CREATE - add a new student
def add(request):
    if request.method == "POST":
        name = request.POST.get("name", "").strip()
        email = request.POST.get("email", "").strip()
        if name and email:
            Student.objects.create(name=name, email=email)
    return redirect("home")


# UPDATE - edit an existing student using its ID
def update(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == "POST":
        name = request.POST.get("name", "").strip()
        email = request.POST.get("email", "").strip()
        if name and email:
            student.name = name
            student.email = email
            student.save()
        return redirect("home")
    students = Student.objects.all()
    return render(request, "studentapp/home.html",
                  {"students": students, "edit_student": student})


# DELETE - remove a student using its ID
def delete(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == "POST":
        student.delete()
    return redirect("home")

```
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Student Management System</title>
  <style>
    body { font-family: "Times New Roman", Times, serif; margin: 10px; color: #000; background: #fff; }
    table { border: 1px solid #888; border-collapse: separate; border-spacing: 2px; margin-top: 10px; }
    th, td { border: 1px solid #888; padding: 2px 6px; text-align: left; }
    th { text-align: center; }
    a { color: #00e; }
    form.box { margin: 10px 0; padding: 10px; border: 1px solid #888; width: fit-content; }
    form.box label { display: inline-block; width: 60px; }
    form.box p { margin: 6px 0; }
    form.inline { display: inline; }
    .linkbtn { background: none; border: none; color: #00e; text-decoration: underline;
               cursor: pointer; font: inherit; padding: 0; }
  </style>
</head>
<body>

  <h1>Student Management System</h1>

  {% if edit_student %}
    <!-- UPDATE form -->
    <form class="box" method="post" action="{% url 'update' edit_student.id %}">
      {% csrf_token %}
      <h3>Edit Student</h3>
      <p><label for="name">Name:</label>
         <input type="text" id="name" name="name" value="{{ edit_student.name }}" required></p>
      <p><label for="email">Email:</label>
         <input type="email" id="email" name="email" value="{{ edit_student.email }}" required></p>
      <button type="submit">Update</button>
      <a href="{% url 'home' %}">Cancel</a>
    </form>
  {% else %}
    <!-- ADD form -->
    <form class="box" method="post" action="{% url 'add' %}">
      {% csrf_token %}
      <h3>Add Student</h3>
      <p><label for="name">Name:</label>
         <input type="text" id="name" name="name" required></p>
      <p><label for="email">Email:</label>
         <input type="email" id="email" name="email" required></p>
      <button type="submit">Save</button>
    </form>
  {% endif %}

  <!-- READ: student list -->
  <table>
    <thead>
      <tr><th>ID</th><th>Name</th><th>Email</th><th>Actions</th></tr>
    </thead>
    <tbody>
      {% for s in students %}
      <tr>
        <td>{{ s.id }}</td>
        <td>{{ s.name }}</td>
        <td>{{ s.email }}</td>
        <td>
          <a href="{% url 'update' s.id %}">Edit</a>
          <form class="inline" method="post" action="{% url 'delete' s.id %}"
                onsubmit="return confirm('Delete {{ s.name|escapejs }}?');">
            {% csrf_token %}
            <button type="submit" class="linkbtn">Delete</button>
          </form>
        </td>
      </tr>
      {% empty %}
      <tr><td colspan="4">No students available.</td></tr>
      {% endfor %}
    </tbody>
  </table>

  <div style="margin-top:10px;">Developed by Krishna Prasath P (Reg. No: 26017238)</div>

</body>
</html>
```
## OUTPUT
<img width="1095" height="492" alt="image" src="https://github.com/user-attachments/assets/de71a707-db29-4643-8bbe-3c85f5123ad9" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


