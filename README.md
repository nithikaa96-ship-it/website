# Ex.05 Restaurant Website
# Date:4/12/26
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
from django.shortcuts import render

def home(request):
    return render(request, 'home.html')

def menu(request):
    return render(request, 'menu.html')

def administration(request):
    return render(request, 'administration.html')
```
# OUTPUT:
![alt text](<Screenshot 2026-12-04 084743.png>)
![alt text](<Screenshot 2026-12-04 084757.png>)
![alt text](<Screenshot 2026-12-04 084827.png>)



# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
