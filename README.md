# Ex08 CAMU Schedule using Bootstrap
## Date:

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
## index.html :
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="container my-5">

        <div class="text-center mb-4">
            <h2 class="text-primary fw-bold">Class Timetable</h2>
            <p class="text-muted">Daily Academic Schedule</p>
        </div>

        <!-- Student Details -->
        <div class="card mb-4 shadow-sm">
            <div class="card-body">
                <h5 class="card-title text-primary">Student Information</h5>
                <p class="mb-1"><strong>Name:</strong> Bhavadharani K</p>
                <p class="mb-1"><strong>Department:</strong> Computer Science</p>
                <p class="mb-0"><strong>Semester:</strong> III</p>
            </div>
        </div>

        <!-- Responsive Timetable -->
        <div class="table-responsive shadow-sm">
            <table class="table table-bordered table-striped table-hover text-center align-middle">

                <thead class="table-primary">
                    <tr>
                        <th>Day</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:00 - 12:00</th>
                        <th>12:00 - 1:00</th>
                        <th>1:00 - 2:00</th>
                        <th>2:00 - 3:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>Java</td>
                        <td>Mathematics</td>
                        <td>DBMS</td>
                        <td>Lunch</td>
                        <td>Python</td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>Python</td>
                        <td>Java</td>
                        <td>English</td>
                        <td>Lunch</td>
                        <td>DBMS</td>
                        <td>Mathematics</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>DBMS</td>
                        <td>Python</td>
                        <td>Java</td>
                        <td>Lunch</td>
                        <td>Mathematics</td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td>Python</td>
                        <td>Lunch</td>
                        <td>Java</td>
                        <td>DBMS</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>English</td>
                        <td>DBMS</td>
                        <td>Mathematics</td>
                        <td>Lunch</td>
                        <td>Python</td>
                        <td>Java</td>
                    </tr>
                </tbody>

            </table>
        </div>

        <!-- Footer -->
        <footer class="text-center mt-5 py-3 bg-primary text-white rounded">
            <p class="mb-0">Designed by Bhavadharani K</p>
            <small>CAMU Schedule | Responsive Web Design using Bootstrap</small>
        </footer>

    </div>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>



## OUTPUT:
<img width="1816" height="916" alt="{02E0BD23-E9D7-4F33-9EE0-26B4048A10FF}" src="https://github.com/user-attachments/assets/4cf5302a-7f2d-4085-b450-4475550b648c" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
