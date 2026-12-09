# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:09.12.2026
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

    <html>
    <head>
        <title>Churn Rate Calculator</title>
    </head>
    <body>

    <h1 align="center">Churn Rate Calculator</h1>

    <form method="post">
        {% csrf_token %}

        <label>Initial Customers Count:</label>
        <input type="number" name="InitCust" min="1" step="any" required>
        <br><br>

        <label>Customers Lost Count:</label>
        <input type="number" name="CustLost" min="0" step="any" required>
        <br><br>

        <input type="submit" value="Calculate">
    </form>

    {% if churn_rate != None %}

        <h2>Calculation Result</h2>

        <p>Initial Customers Count: {{ ICC }}</p>

        <p>Customers Lost Count: {{ CLC }}</p>

        <h2>Churn Rate: {{ churn_rate }}%</h2>

    {% endif %}

    </body>
    </html>


    views.py
    
    
    from django.shortcuts import render
    
    def Churn_rate(request):
        ICC = 0
        CLC = 0
        churn_rate = None

    if request.method == 'POST':
        try:
            ICC = float(request.POST.get('InitCust', 0))
            CLC = float(request.POST.get('CustLost', 0))

            if ICC > 0 and 0 <= CLC <= ICC:
                churn_rate = round((CLC / ICC) * 100, 2)

        except ValueError:
            churn_rate = None

    return render(request, 'math.html', {
        'ICC': ICC,
        'CLC': CLC,
        'churn_rate': churn_rate
    })
    urls.py
    
    from django.urls import path
    from . import views
    
    urlpatterns = [
        path('', views.Churn_rate, name='Churn_rate'),
    ]
    

## OUTPUT
<img width="1037" height="510" alt="Screenshot 2026-12-09 133851" src="https://github.com/user-attachments/assets/3833c5fa-6a87-4909-8151-0f9fc25702e4" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


