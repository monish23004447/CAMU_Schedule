# Ex08 CAMU Schedule using Bootstrap
## Date: 06/12/2026
NAME : MONISHKUMAR V
REG NO : 212223040116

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
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

    <nav class="navbar navbar-expand-lg navbar-light bg-light">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="menu">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#">Discover</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Animation</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Branding</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Illustration</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Mobile</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Web Design</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <section class="text-center py-5" style="background:#fce7ef;">
        <h1>Discover the World's<br>Top Creative Work</h1>
        <p>Explore inspiring designs from creative professionals around the world.</p>
        <input type="text" placeholder="Search designs or designers">
        <button class="btn btn-dark">Search</button>
    </section>

    <div class="container py-5">
       <h2 class="text-center mb-4">CAMU Schedule</h2>
       <!-- Welcome Section -->
<div class="container mt-5">
    <div class="p-5 mb-4 bg-primary text-white rounded-3 text-center">
        <h1>Welcome to CAMU Schedule</h1>
        <p class="lead">
            Manage your classes, subjects and weekly timetable in one place.
        </p>
        <button class="btn btn-light mt-3">View Timetable</button>
    </div>
</div>
       <div class="container mt-5">
           <h3 class="text-center
        mb-4">Weekly Class Timetable</h3>
    <h3 class="text-center mb-4">Weekly Class Timetable</h3>

    <div class="table-responsive">
        <table class="table table-bordered table-striped text-center">
            <thead class="table-dark">
                <tr>
                    <th>Day</th>
                    <th>9:00 - 10:00</th>
                    <th>10:00 - 11:00</th>
                    <th>11:00 - 12:00</th>
                    <th>12:00 - 1:00</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>Monday</td>
                    <td>Python</td>
                    <td>DBMS</td>
                    <td>Web Development</td>
                    <td>Lunch</td>
                </tr>
                <tr>
                    <td>Tuesday</td>
                    <td>DBMS</td>
                    <td>Python</td>
                    <td>Mathematics</td>
                    <td>Lunch</td>
                </tr>
                <tr>
                    <td>Wednesday</td>
                    <td>Web Development</td>
                    <td>Python</td>
                    <td>DBMS</td>
                    <td>Lunch</td>
                </tr>
                <tr>
                    <td>Thursday</td>
                    <td>Mathematics</td>
                    <td>DBMS</td>
                    <td>Python</td>
                    <td>Lunch</td>
                </tr>
                <tr>
                    <td>Friday</td>
                    <td>Python</td>
                    <td>Web Development</td>
                    <td>Mathematics</td>
                    <td>Lunch</td>
                </tr>
            </tbody>
        </table>
    </div>
</div>
<!-- Subjects Section -->
<div class="container mt-5 mb-5">
    <h3 class="text-center mb-4">My Subjects</h3>

    <div class="row g-4">

        <div class="col-md-4">
            <div class="card shadow h-100">
                <div class="card-body text-center">
                    <h5 class="card-title">Python</h5>
                    <p class="card-text">Learn programming and problem solving.</p>
                </div>
            </div>
        </div>

        <div class="col-md-4">
            <div class="card shadow h-100">
                <div class="card-body text-center">
                    <h5 class="card-title">DBMS</h5>
                    <p class="card-text">Learn database management systems.</p>
                </div>
            </div>
        </div>

        <div class="col-md-4">
            <div class="card shadow h-100">
                <div class="card-body text-center">
                    <h5 class="card-title">Web Development</h5>
                    <p class="card-text">Learn to build responsive websites.</p>
                </div>
            </div>
        </div>

    </div>
</div>
<p class="text-center text-muted">
    View your daily class timetable and schedule
</p>
        <div class="row mt-4">
            <div class="col-md-4 mb-3">
                <div class="card p-3">
                    <h5>Creative Website Design</h5>
                    <p>Alex Morgan</p>
                </div>
            </div>
            <div class="col-md-4 mb-3">
                <div class="card p-3">
                    <h5>Modern Dashboard</h5>
                    <p>Sarah James</p>
                </div>
            </div>
            <div class="col-md-4 mb-3">
                <div class="card p-3">
                    <h5>Creative Branding</h5>
                    <p>John Smith</p>
                </div>
            </div>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<!-- Footer Section -->
<footer class="bg-dark text-white text-center p-3 mt-5">
    <p class="mb-0">© 2026 CAMU Schedule | All Rights Reserved</p>
    <small>Designed for Students</small>
</footer>
</body>
</html>

```

## OUTPUT:

<img width="1891" height="897" alt="Screenshot 2026-12-06 134851" src="https://github.com/user-attachments/assets/5b0b2d38-31a7-4f85-b3ce-b8e8e490131c" />

<img width="1861" height="888" alt="Screenshot 2026-12-06 135234" src="https://github.com/user-attachments/assets/e3bbc206-a091-466d-b676-839ad2f6ad0e" />



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
