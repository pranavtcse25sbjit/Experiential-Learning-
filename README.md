# Experiential-Learning-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Admin Panel (HTML Only)</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-white text-dark">

<div class="container-fluid">
<div class="row">

<!-- Sidebar -->
<div class="col-md-2 p-3 border-end bg-white">
<h4>Admin</h4>
<a href="#" class="d-block mb-2 text-decoration-none text-dark">Dashboard</a>
<a href="#" class="d-block mb-2 text-decoration-none text-dark">Users</a>
<a href="#" class="d-block mb-2 text-decoration-none text-dark">Logs</a>
<a href="#" class="d-block mb-2 text-decoration-none text-dark">Settings</a>
</div>

<!-- Main Content -->
<div class="col-md-10 p-4">
<h2 class="mb-4">Server Dashboard</h2>

<!-- Cards -->
<div class="row g-3">
<div class="col-md-3">
<div class="card border">
<div class="card-body">
<h5>Users</h5>
<h3>1250</h3>
</div>
</div>
</div>

<div class="col-md-3">
<div class="card border">
<div class="card-body">
<h5>Requests</h5>
<h3>320</h3>
</div>
</div>
</div>

<div class="col-md-3">
<div class="card border">
<div class="card-body">
<h5>Errors</h5>
<h3>8</h3>
</div>
</div>
</div>

<div class="col-md-3">
<div class="card border">
<div class="card-body">
<h5>Uptime</h5>
<h3>99.9%</h3>
</div>
</div>
</div>
</div>

<!-- Progress Bars -->
<div class="mt-5">
<h4>Server Usage</h4>

<label>CPU Usage</label>
<div class="progress mb-3">
<div class="progress-bar bg-dark" style="width:70%">70%</div>
</div>

<label>RAM Usage</label>
<div class="progress mb-3">
<div class="progress-bar bg-dark" style="width:60%">60%</div>
</div>

<label>Disk Usage</label>
<div class="progress mb-3">
<div class="progress-bar bg-dark" style="width:50%">50%</div>
</div>
</div>

<!-- Logs -->
<div class="mt-5">
<h4>Server Logs</h4>
<textarea class="form-control" rows="10" readonly>
[INFO] Server started successfully
[INFO] User login: admin
[INFO] Database connected
[WARNING] CPU usage high
[INFO] Backup completed
</textarea>
</div>

</div>
</div>
</div>

</body>
</html>
