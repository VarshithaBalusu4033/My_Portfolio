<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Varshitha Balusu | Portfolio</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">

  <style>

    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      scroll-behavior:smooth;
    }

    body{
      background:#f8f5ef;
      color:#1e1e1e;
      font-family:'Inter',sans-serif;
      line-height:1.7;
    }

    a{
      text-decoration:none;
      color:inherit;
    }

    .container{
      width:90%;
      max-width:1200px;
      margin:auto;
    }

    nav{
      position:fixed;
      width:100%;
      top:0;
      background:rgba(248,245,239,0.95);
      backdrop-filter:blur(10px);
      border-bottom:1px solid #d6d1c7;
      z-index:1000;
    }

    .nav-content{
      display:flex;
      justify-content:space-between;
      align-items:center;
      padding:18px 0;
    }

    .logo{
      font-family:'Cormorant Garamond',serif;
      font-size:32px;
      font-weight:700;
      letter-spacing:1px;
    }

    .nav-links{
      display:flex;
      gap:28px;
      font-size:15px;
    }

    .nav-links a:hover{
      color:#8b6b3f;
      transition:0.3s;
    }

    .hero{
      min-height:100vh;
      display:flex;
      align-items:center;
      padding-top:100px;
    }

    .hero-content{
      display:grid;
      grid-template-columns:1.2fr 0.8fr;
      gap:60px;
      align-items:center;
    }

    .hero-text h3{
      font-size:18px;
      margin-bottom:12px;
      color:#8b6b3f;
      letter-spacing:1px;
    }

    .hero-text h1{
      font-family:'Cormorant Garamond',serif;
      font-size:78px;
      line-height:1;
      margin-bottom:25px;
    }

    .hero-text p{
      font-size:17px;
      color:#444;
      margin-bottom:35px;
      max-width:650px;
    }

    .buttons{
      display:flex;
      gap:18px;
      flex-wrap:wrap;
    }

    .btn{
      padding:13px 28px;
      border-radius:0;
      border:1px solid #1e1e1e;
      font-weight:500;
      transition:0.3s;
    }

    .btn:hover{
      background:#1e1e1e;
      color:#fff;
    }

    .hero-box{
      border:1px solid #c8c1b6;
      padding:40px;
      background:#f2ede4;
    }

    .hero-box h2{
      font-family:'Cormorant Garamond',serif;
      font-size:38px;
      margin-bottom:18px;
    }

    section{
      padding:100px 0;
    }

    .section-title{
      font-family:'Cormorant Garamond',serif;
      font-size:52px;
      text-align:center;
      margin-bottom:60px;
      font-weight:700;
    }

    .about-grid,
    .achievement-grid,
    .projects-grid{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:30px;
    }

    .card{
      background:#fff;
      padding:35px;
      border:1px solid #d8d1c7;
    }

    .card h3{
      font-family:'Cormorant Garamond',serif;
      font-size:32px;
      margin-bottom:15px;
    }

    .skills{
      display:flex;
      flex-wrap:wrap;
      gap:15px;
      justify-content:center;
    }

    .skill{
      border:1px solid #1e1e1e;
      padding:12px 20px;
      background:#fff;
      font-size:15px;
    }

    .project-card{
      background:#fff;
      border:1px solid #d8d1c7;
      padding:35px;
      transition:0.3s;
    }

    .project-card:hover{
      transform:translateY(-5px);
    }

    .project-card h3{
      font-family:'Cormorant Garamond',serif;
      font-size:34px;
      margin-bottom:15px;
    }

    .project-card p{
      color:#444;
    }

    ul{
      padding-left:18px;
    }

    .contact{
      text-align:center;
      background:#f2ede4;
      padding:60px 30px;
      border:1px solid #d8d1c7;
    }

    .contact h2{
      font-family:'Cormorant Garamond',serif;
      font-size:48px;
      margin-bottom:20px;
    }

    footer{
      text-align:center;
      padding:25px;
      border-top:1px solid #d8d1c7;
      color:#555;
    }

    @media(max-width:900px){

      .hero-content{
        grid-template-columns:1fr;
      }

      .hero-text h1{
        font-size:56px;
      }

      .nav-content{
        flex-direction:column;
        gap:15px;
      }

      .nav-links{
        flex-wrap:wrap;
        justify-content:center;
      }

    }

    @media(max-width:600px){

      .hero-text h1{
        font-size:42px;
      }

      .section-title{
        font-size:40px;
      }

    }

  </style>
</head>
<body>

  <nav>
    <div class="container nav-content">
      <div class="logo">Varshitha Balusu</div>

      <div class="nav-links">
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#achievements">Achievements</a>
        <a href="#contact">Contact</a>
      </div>
    </div>
  </nav>


  <section class="hero">
    <div class="container hero-content">

      <div class="hero-text">
        <h3>Mechanical Engineering Student • Data Analyst • Tech Explorer</h3>

        <h1>Varshitha<br>Balusu</h1>

        <p>
          Passionate about combining engineering, data analytics, web development, and intelligent technologies to build practical real-world solutions. Interested in Mechatronics, EV Technology, Product Design, AI-driven systems, and modern software development.
        </p>

        <div class="buttons">
          <a href="#projects" class="btn">View Projects</a>
          <a href="#contact" class="btn">Contact Me</a>
        </div>
      </div>

      <div class="hero-box">
        <h2>Career Interests</h2>

        <p>
          • Data Analytics & Visualization<br>
          • Machine Learning & AI<br>
          • Mechatronics Systems<br>
          • Design Thinking & Innovation<br>
          • Electric & Autonomous Vehicles<br>
          • Product & System Development<br>
          • SQL & Power BI Dashboards
        </p>
      </div>

    </div>
  </section>


  <section id="about">
    <div class="container">

      <h2 class="section-title">About Me</h2>

      <div class="about-grid">

        <div class="card">
          <h3>Profile</h3>

          <p>
            I am a Mechanical Engineering student with interests across technology, intelligent systems, analytics, and product development. I enjoy building practical projects, learning modern technologies, and combining engineering with software-driven solutions.
          </p>
        </div>

        <div class="card">
          <h3>Academic Areas</h3>

          <ul>
            <li>BTMS & Thermal Systems</li>
            <li>Mechatronics Engineering</li>
            <li>Design Thinking & Product Design</li>
            <li>Machine Learning Fundamentals</li>
            <li>Data Analytics & Visualization</li>
            <li>Materials Processing Technology</li>
          </ul>
        </div>

      </div>
    </div>
  </section>


  <section id="skills">
    <div class="container">

      <h2 class="section-title">Skills</h2>

      <div class="about-grid">

        <div class="card">
          <h3>Programming & Analytics</h3>

          <ul>
            <li>Python</li>
            <li>SQL</li>
            <li>Power BI</li>
            <li>Microsoft Excel</li>
            <li>Pandas & NumPy</li>
            <li>Scikit-Learn</li>
            <li>Data Cleaning & Preprocessing</li>
            <li>Data Visualization</li>
            <li>Feature Engineering</li>
            <li>Regression & Classification Models</li>
            <li>Machine Learning Fundamentals</li>
            <li>Exploratory Data Analysis</li>
          </ul>

        </div>

        <div class="card">
          <h3>Engineering & Technical Skills</h3>

          <ul>
            <li>Mechatronics Systems</li>
            <li>Battery Thermal Management Systems (BTMS)</li>
            <li>Design Thinking & Product Design</li>
            <li>Materials Processing Technology</li>
            <li>Automation Concepts</li>
            <li>Vehicle Pollution Monitoring Systems</li>
            <li>Thermal System Analysis</li>
            <li>Engineering Problem Solving</li>
            <li>Research & Documentation</li>
            <li>Project Development</li>
            <li>Sustainable Vehicle Concepts</li>
          </ul>

        </div>

        <div class="card">
          <h3>Development & Tools</h3>

          <ul>
            <li>HTML & CSS</li>
            <li>Git & GitHub</li>
            <li>Jupyter Notebook</li>
            <li>Google Colab</li>
            <li>Power BI Dashboard Development</li>
            <li>SQL Database Handling</li>
            <li>Presentation & Communication</li>
            <li>Team Collaboration</li>
            <li>Analytical Thinking</li>
            <li>Quick Learning Ability</li>
          </ul>

        </div>

      </div>

    </div>
  </section>


  <section id="projects">
    <div class="container">

      <h2 class="section-title">Projects</h2>

      <div class="projects-grid">

        <div class="project-card">
          <h3>Vehicle Pollution Detection & Filtration System</h3>

          <p>
            Developed a smart vehicle-mounted pollution monitoring and filtration system using MQ-135 sensors, activated carbon filters, and mechatronics concepts to reduce harmful emissions.
          </p>
        </div>

        <div class="project-card">
          <h3>Battery Thermal Management System (BTMS)</h3>

          <p>
            Worked on thermal management concepts for EV battery systems focusing on heat dissipation, cooling efficiency, battery safety, and sustainable vehicle performance.
          </p>
        </div>

        <div class="project-card">
          <h3>Credit Card Fraud Detection System</h3>

          <p>
            Built a machine learning classification project to identify fraudulent transactions using preprocessing, feature engineering, model training, and evaluation techniques.
          </p>
        </div>

        <div class="project-card">
          <h3>Netflix Content Strategy Analysis</h3>

          <p>
            Performed SQL and analytics-based exploration on Netflix datasets to study content trends, audience patterns, genre distribution, and business insights.
          </p>
        </div>

        <div class="project-card">
          <h3>Machine Learning Project</h3>

          <p>
            Worked on regression, logistic regression, KNN, SVM, and feature engineering projects using Scikit-learn and Python with real-world datasets.
          </p>
        </div>

        <div class="project-card">
          <h3>Credit Card Dashboard Analysis</h3>

          <p>
            Designed an SQL-backed Power BI dashboard to analyze customer spending behavior, transaction patterns, KPIs, and customer segmentation.
          </p>
        </div>

        <div class="project-card">
          <h3>Design Thinking Innovation Projects</h3>

          <p>
            Worked on user-focused engineering and product design concepts using ideation, prototyping, sustainability analysis, and innovative problem-solving methods.
          </p>
        </div>

      </div>
    </div>
  </section>


  <section id="achievements">
    <div class="container">

      <h2 class="section-title">Achievements & Positions</h2>

      <div class="achievement-grid">

        <div class="card">
          <h3>Academic & Technical Achievements</h3>

          <ul>
            <li>Built a Vehicle Pollution Detection & Filtration System using MQ-135 sensors and filtration concepts</li>
            <li>Developed Credit Card Fraud Detection project using Machine Learning classification models</li>
            <li>Designed SQL and Power BI dashboards for Credit Card and Netflix analytics projects</li>
            <li>Worked on Machine Learning algorithms including Logistic Regression, KNN, and SVM</li>
            <li>Performed feature engineering and data preprocessing using real-world datasets</li>
            <li>Worked on Battery Thermal Management System concepts for electric vehicles</li>
            <li>Explored Design Thinking methods for innovative engineering solutions</li>
          </ul>

        </div>

        <div class="card">
          <h3>Research & Learning Areas</h3>

          <ul>
            <li>Artificial Intelligence & Machine Learning</li>
            <li>Data Analytics & Business Intelligence</li>
            <li>Electric Vehicles & Autonomous Systems</li>
            <li>Mechatronics & Intelligent Systems</li>
            <li>Automation & Smart Technologies</li>
            <li>Product Innovation & System Design</li>
            <li>Future Mobility Technologies</li>
          </ul>

        </div>

        <div class="card">
          <h3>Leadership & Positions</h3>

          <ul>
            <li>Worked collaboratively in technical and academic project teams</li>
            <li>Actively participated in project presentations and documentation work</li>
            <li>Contributed to innovation and idea-development discussions in engineering projects</li>
            <li>Focused on continuous self-learning through projects and hands-on implementation</li>
            <li>Managed analytics and engineering project workflows independently</li>
          </ul>

        </div>

      </div>
    </div>
  </section>


  <section id="contact">
    <div class="container">

      <div class="contact">

        <h2>Contact</h2>

        <p><strong>Email:</strong> varshi.balusu@gmail.com</p>
        <p><strong>LinkedIn:</strong> linkedin.com/in/varshitha-balusu</p>
        <p><strong>GitHub:</strong> github.com/varshithabalusu4033</p>

      </div>

    </div>
  </section>


  <footer>
    <p>© 2026 Varshitha Balusu • Portfolio Website</p>
  </footer>

</body>
</html>
