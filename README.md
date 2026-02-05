<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Profile Page</title>
  <!-- Font Awesome for icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: orange;
      color: #333;
    }
    .container {
      max-width: 800px;
      margin: 50px auto;
      background: #fff;
      border-radius: 8px;
      padding: 20px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }
    .header {
      cursor: pointer;
      padding: 15px;
      margin: 10px 0;
      background: #f1f1f1;
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 18px;
      font-weight: bold;
      transition: background 0.3s;
    }
    .header:hover {
      background: #ddd;
    }
    .content {
      display: none;
      padding: 10px 15px;
      border-left: 3px solid orange;
      margin-bottom: 10px;
      animation: fadeIn 0.5s;
    }
    @keyframes fadeIn {
      from {opacity: 0;}
      to {opacity: 1;}
    }
    .icon {
      margin-right: 10px;
      color: orange;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="header" onclick="toggleContent('summary')">
      <span><i class="fas fa-user icon"></i> Summary</span>
      <i class="fas fa-chevron-down"></i>
    </div>
    <div id="summary" class="content">
      Actively working in Reliance Industries Ltd. as a Trainee Engineer in Construction Project Management, Execution Scheduling, Controlling & Planning.
    </div>

    <div class="header" onclick="toggleContent('experience')">
      <span><i class="fas fa-briefcase icon"></i> Experience</span>
      <i class="fas fa-chevron-down"></i>
    </div>
    <div id="experience" class="content">
      <ul>
        <li>Reliance Industries Limited – ACE Projects (Jan 2025 - Present)</li>
        <li>Engineering Trainee (Nov 2023 - Jan 2025)</li>
        <li>Alembic Pharmaceuticals Limited – Graduate Engineering Trainee (Jul 2023 - Sep 2023)</li>
      </ul>
    </div>

    <div class="header" onclick="toggleContent('education')">
      <span><i class="fas fa-graduation-cap icon"></i> Education</span>
      <i class="fas fa-chevron-down"></i>
    </div>
    <div id="education" class="content">
      <ul>
        <li>Bachelor’s in Civil Engineering – MSU Baroda</li>
        <li>Diploma in Civil Engineering – Shri K.J Polytechnic Bharuch</li>
        <li>Higher Secondary – St. Paul’s School Ankleshwar</li>
      </ul>
    </div>

    <div class="header" onclick="toggleContent('skills')">
      <span><i class="fas fa-lightbulb icon"></i> Skills</span>
      <i class="fas fa-chevron-down"></i>
    </div>
    <div id="skills" class="content">
      Project Implementation, Solution Delivery, Project Lifecycle Management
    </div>
  </div>

  <script>
    function toggleContent(id) {
      const content = document.getElementById(id);
      const allContents = document.querySelectorAll('.content');
      allContents.forEach(c => {
        if (c !== content) c.style.display = 'none';
      });
      content.style.display = (content.style.display === 'block') ? 'none' : 'block';
    }
  </script>
</body>
</html>
