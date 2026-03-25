<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gowthami M | Portfolio</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; scroll-behavior: smooth; }
    body { font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: #f5f7fb; color: #1a2c3e; line-height: 1.5; }
    .container { max-width: 1100px; margin: 0 auto; padding: 0 24px; }
    
    /* Header */
    header { background: #ffffff; border-bottom: 1px solid #e2e8f0; position: sticky; top: 0; z-index: 100; }
    .nav-bar { display: flex; justify-content: space-between; align-items: center; padding: 1rem 0; flex-wrap: wrap; gap: 1rem; }
    .logo h2 { font-size: 1.6rem; font-weight: 700; color: #1e4668; letter-spacing: -0.3px; }
    .logo p { font-size: 0.75rem; color: #5a6e7c; }
    .nav-links { display: flex; gap: 1.8rem; list-style: none; }
    .nav-links a { text-decoration: none; font-weight: 500; color: #2c3e50; transition: 0.2s; font-size: 0.9rem; }
    .nav-links a:hover { color: #2c6280; }
    .btn-outline { border: 1.5px solid #2c6280; background: transparent; padding: 6px 18px; border-radius: 30px; text-decoration: none; font-weight: 600; font-size: 0.85rem; color: #2c6280; transition: 0.2s; }
    .btn-outline:hover { background: #2c6280; color: white; }
    
    /* Sections */
    section { padding: 3rem 0; border-bottom: 1px solid #e4e9f0; }
    .section-title { font-size: 1.8rem; font-weight: 700; color: #1e3a5f; margin-bottom: 1.8rem; position: relative; display: inline-block; }
    .section-title:after { content: ''; position: absolute; bottom: -6px; left: 0; width: 50%; height: 3px; background: #2c6280; border-radius: 2px; }
    
    /* About - clean, no images */
    .about-text h3 { font-size: 1.6rem; font-weight: 700; color: #1e3a5f; margin-bottom: 0.3rem; }
    .highlight { color: #2c6280; font-weight: 600; }
    .about-text p { margin: 0.8rem 0; color: #2c3e50; font-size: 0.98rem; line-height: 1.5; }
    .info-badge { display: inline-flex; align-items: center; gap: 0.5rem; background: #eef2f7; padding: 0.3rem 1rem; border-radius: 30px; font-size: 0.85rem; color: #2c6280; margin: 0.5rem 0; }
    
    /* Skills */
    .skills-wrapper { display: flex; flex-wrap: wrap; gap: 0.8rem; margin-top: 0.5rem; }
    .skill { background: white; border: 1px solid #dce5ec; padding: 0.45rem 1.2rem; border-radius: 40px; font-size: 0.85rem; font-weight: 500; transition: 0.2s; }
    .skill i { margin-right: 6px; color: #2c6280; }
    .skill:hover { border-color: #2c6280; transform: translateY(-2px); background: #fafcfd; }
    
    /* Projects */
    .projects-grid { display: flex; flex-wrap: wrap; gap: 1.5rem; margin-top: 1rem; }
    .project-card { background: white; border-radius: 18px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,0.04); flex: 1 1 280px; border: 1px solid #e2e8f0; transition: 0.2s; }
    .project-card:hover { transform: translateY(-3px); box-shadow: 0 10px 20px rgba(0,0,0,0.05); }
    .project-icon { background: #f0f4fa; height: 110px; display: flex; align-items: center; justify-content: center; font-size: 2.6rem; color: #2c6280; }
    .project-content { padding: 1.2rem; }
    .project-content h3 { font-size: 1.1rem; font-weight: 700; margin-bottom: 0.4rem; }
    .project-content p { color: #4a627a; font-size: 0.85rem; margin-bottom: 0.8rem; line-height: 1.4; }
    .tech { font-size: 0.7rem; background: #eef2f7; padding: 0.2rem 0.7rem; border-radius: 20px; display: inline-block; }
    
    /* Resume */
    .resume-card { background: #eef2f7; text-align: center; padding: 1.8rem; border-radius: 28px; }
    .download-btn { background: #1e4668; color: white; padding: 10px 28px; border-radius: 40px; text-decoration: none; font-weight: 600; display: inline-flex; align-items: center; gap: 10px; border: none; cursor: pointer; transition: 0.2s; font-size: 0.95rem; }
    .download-btn:hover { background: #2c6280; transform: scale(1.01); }
    
    /* Contact */
    .contact-grid { display: flex; flex-wrap: wrap; gap: 2rem; }
    .contact-details { flex: 1; background: white; padding: 1.5rem; border-radius: 24px; border: 1px solid #e2e8f0; }
    .contact-item { display: flex; align-items: center; gap: 1rem; margin-bottom: 1.2rem; font-size: 0.9rem; }
    .contact-item i { width: 34px; height: 34px; background: #eef2f7; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; color: #2c6280; }
    .social-box { flex: 0.8; background: white; padding: 1.5rem; border-radius: 24px; text-align: center; border: 1px solid #e2e8f0; }
    .social-icons a { color: #2c3e50; font-size: 1.6rem; margin: 0 12px; transition: 0.2s; display: inline-block; }
    .social-icons a:hover { color: #2c6280; transform: translateY(-2px); }
    
    footer { background: white; text-align: center; padding: 1.5rem; font-size: 0.8rem; color: #5a6e7c; border-top: 1px solid #e2e8f0; }
    @media (max-width: 768px) {
      .nav-bar { flex-direction: column; }
      .nav-links { gap: 1rem; flex-wrap: wrap; justify-content: center; }
      .section-title:after { left: 50%; transform: translateX(-50%); width: 50px; }
      .section-title { display: block; text-align: center; }
      .contact-grid { flex-direction: column; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <div class="nav-bar">
        <div class="logo">
          <h2>Gowthami M</h2>
          <p>Full Stack Developer | DSA</p>
        </div>
        <ul class="nav-links">
          <li><a href="#home">Home</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#skills">Skills</a></li>
          <li><a href="#projects">Projects</a></li>
          <li><a href="#resume">Resume</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
        <a href="#resume" class="btn-outline"><i class="fas fa-file-pdf"></i> Resume</a>
      </div>
    </div>
  </header>

  <main>
    <section id="home" style="padding: 2rem 0 2.5rem;">
      <div class="container" style="text-align: center;">
        <h1 style="font-size: 2.5rem; font-weight: 800; color: #1e3a5f;">Hi, I'm <span style="color: #2c6280;">Gowthami</span></h1>
        <p style="font-size: 1.1rem; margin-top: 0.6rem; color: #3a5a78; max-width: 550px; margin-inline: auto;">Computer Science student | Building impactful full-stack solutions</p>
        <div style="margin-top: 1.5rem;">
          <a href="#projects" style="background: #1e4668; color: white; padding: 8px 26px; border-radius: 40px; text-decoration: none; font-weight: 500;">View Projects</a>
        </div>
      </div>
    </section>

    <section id="about">
  <div class="container">
    <h2 class="section-title">About Me</h2>

    <!-- Add this image block -->
    <div style="text-align:center; margin-bottom: 20px;">
      <img src="goms_pic.jpeg" alt="Gowthami"
           style="width:160px; height:160px; border-radius:50%; object-fit:cover; border:4px solid #2c6280;">
    </div>

    <div class="about-text">
          <h3>Gowthami M <span class="highlight">| B.E Computer Science</span></h3>
          <div class="info-badge"><i class="fas fa-map-marker-alt"></i> Tamil Nadu, India</div>
          <p>Computer Science undergraduate at Government College of Engineering, Salem (2027 batch). Passionate about Full Stack Development, Data Structures & Algorithms, and cloud technologies. I enjoy building resilient web applications with clean architecture and user-centric design.</p>
          <p><strong>Areas of Interest:</strong> Full Stack Web Development, DSA, Cloud Computing (OCI Certified).</p>
          <p><strong>Academic excellence:</strong> 93.83% in Higher Secondary, CGPA 8.4 (current).</p>
          <p>I actively solve DSA problems and contribute to open-source tools. Looking forward to internships where I can innovate and grow.</p>
        </div>
      </div>
    </section>

    <section id="skills">
      <div class="container">
        <h2 class="section-title">Technical Skills</h2>
        <div class="skills-wrapper">
          <div class="skill"><i class="fab fa-java"></i> Java</div>
          <div class="skill"><i class="fas fa-code"></i> C/C++</div>
          <div class="skill"><i class="fab fa-js"></i> JavaScript</div>
          <div class="skill"><i class="fab fa-html5"></i> HTML5/CSS3</div>
          <div class="skill"><i class="fab fa-node"></i> Node.js/Express</div>
          <div class="skill"><i class="fas fa-database"></i> MongoDB</div>
          <div class="skill"><i class="fas fa-chart-line"></i> DSA</div>
          <div class="skill"><i class="fab fa-github"></i> Git/GitHub</div>
          <div class="skill"><i class="fas fa-cloud"></i> Oracle Cloud (AI)</div>
        </div>
      </div>
    </section>

    <section id="projects">
      <div class="container">
        <h2 class="section-title">Projects</h2>
        <div class="projects-grid">
          <div class="project-card">
            <div class="project-icon"><i class="fas fa-qrcode"></i></div>
            <div class="project-content">
              <h3>QR Visitor Tracking</h3>
              <p>Offline-first visitor management with local storage sync, QR scanning, and real-time dashboard.</p>
              <span class="tech">MERN Stack</span>
            </div>
          </div>
          <div class="project-card">
            <div class="project-icon"><i class="fas fa-id-card"></i></div>
            <div class="project-content">
              <h3>Portfolio Website</h3>
              <p>Responsive modern portfolio with clean UI, projects showcase, and dynamic resume generator.</p>
              <span class="tech">HTML5, CSS3, JS</span>
            </div>
          </div>
          <div class="project-card">
            <div class="project-icon"><i class="fas fa-cloud-upload-alt"></i></div>
            <div class="project-content">
              <h3>Local-First Data Manager</h3>
              <p>Offline-first utility using IndexedDB and background sync for progressive web apps.</p>
              <span class="tech">JS, IndexedDB</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="resume">
      <div class="container">
        <h2 class="section-title">Resume</h2>
        <div class="resume-card">
          <p style="margin-bottom: 1rem;">Download my detailed resume (PDF) with education, certifications & experience.</p>
          <button id="downloadPDFBtn" class="download-btn"><i class="fas fa-download"></i> Download Resume</button>
        </div>
      </div>
    </section>

    <section id="contact">
      <div class="container">
        <h2 class="section-title">Get in Touch</h2>
        <div class="contact-grid">
          <div class="contact-details">
            <div class="contact-item"><i class="fas fa-envelope"></i> <span>Gowthamims2006@gmail.com</span></div>
            <div class="contact-item"><i class="fas fa-phone-alt"></i> <span>+91 6383949553</span></div>
            <div class="contact-item"><i class="fas fa-map-marker-alt"></i> <span>Tamil Nadu, India</span></div>
            <div class="contact-item"><i class="fab fa-github"></i> <span>github.com/gowthami-dev</span></div>
          </div>
          <div class="social-box">
            <h4 style="margin-bottom: 0.8rem;">Connect</h4>
            <div class="social-icons">
              <a href="#"><i class="fab fa-linkedin"></i></a>
              <a href="#"><i class="fab fa-github"></i></a>
              <a href="#"><i class="fab fa-twitter"></i></a>
              <a href="mailto:Gowthamims2006@gmail.com"><i class="fas fa-envelope"></i></a>
            </div>
            <p style="margin-top: 1rem; font-size: 0.8rem;">Open for internships & collaborations</p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p>&copy; 2025 Gowthami M | Full Stack Developer</p>
    </div>
  </footer>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.31/jspdf.plugin.autotable.min.js"></script>
  <script>
    (function() {
      const btn = document.getElementById('downloadPDFBtn');
      const topBtn = document.querySelector('.btn-outline');
      
      const generateResume = () => {
        const { jsPDF } = window.jspdf;
        const doc = new jsPDF({ unit: 'mm', format: 'a4' });
        
        doc.setFillColor(248, 250, 252);
        doc.rect(0, 0, 210, 297, 'F');
        
        doc.setFontSize(24);
        doc.setTextColor(30, 58, 95);
        doc.setFont("helvetica", "bold");
        doc.text("Gowthami M", 20, 25);
        
        doc.setFontSize(10);
        doc.setTextColor(70, 80, 100);
        doc.setFont("helvetica", "normal");
        doc.text("Computer Science Student | Full Stack Developer", 20, 33);
        doc.line(20, 37, 190, 37);
        
        doc.setFontSize(9);
        doc.text("+91 6383949553     Gowthamims2006@gmail.com     Tamil Nadu, India", 20, 44);
        
        // Education
        doc.setFontSize(12);
        doc.setTextColor(30, 58, 95);
        doc.setFont("helvetica", "bold");
        doc.text("EDUCATION", 20, 55);
        doc.setFont("helvetica", "normal");
        doc.setFontSize(9.5);
        doc.text("B.E Computer Science - Government College of Engineering, Salem | 2027 | CGPA: 8.4", 22, 63);
        doc.text("Higher Secondary (12th) - 93.83% | 2023", 22, 69);
        doc.text("Secondary (10th) - 91.2% | 2021", 22, 75);
        
        // Skills
        doc.setFontSize(12);
        doc.setFont("helvetica", "bold");
        doc.text("TECHNICAL SKILLS", 20, 86);
        doc.setFont("helvetica", "normal");
        doc.setFontSize(9);
        const skillsArr = ["Java, C, C++", "JavaScript, HTML5, CSS3", "Node.js, Express, MongoDB", "Data Structures & Algorithms", "Git, GitHub, Oracle Cloud (AI)"];
        let y = 94;
        skillsArr.forEach(s => { doc.text(`• ${s}`, 22, y); y += 5; });
        
        // Certifications
        doc.setFontSize(12);
        doc.setFont("helvetica", "bold");
        doc.text("CERTIFICATIONS", 20, y + 4);
        y += 11;
        doc.setFontSize(9);
        doc.text("• Oracle Cloud Infrastructure AI Foundations Associate", 22, y); y += 5;
        doc.text("• Java Programming Masterclass - Udemy", 22, y); y += 5;
        doc.text("• Full Stack Development Bootcamp", 22, y); y += 8;
        
        // Projects
        doc.setFontSize(12);
        doc.setFont("helvetica", "bold");
        doc.text("PROJECTS", 20, y + 2);
        y += 8;
        doc.setFont("helvetica", "bold");
        doc.setFontSize(9.5);
        doc.text("QR Visitor Tracking System", 22, y); y += 5;
        doc.setFont("helvetica", "normal");
        doc.text("Offline-first visitor management with QR sync, MERN stack", 24, y); y += 5;
        doc.setFont("helvetica", "bold");
        doc.text("Developer Portfolio", 22, y); y += 5;
        doc.setFont("helvetica", "normal");
        doc.text("Responsive modern portfolio with resume generator", 24, y); y += 5;
        doc.setFont("helvetica", "bold");
        doc.text("Local-First Data Manager", 22, y); y += 5;
        doc.setFont("helvetica", "normal");
        doc.text("IndexedDB + background sync utility for PWA", 24, y); y += 8;
        
        // Achievements
        doc.setFontSize(10);
        doc.setFont("helvetica", "bold");
        doc.text("ACHIEVEMENTS", 20, y + 2);
        y += 6;
        doc.setFontSize(8.5);
        doc.setFont("helvetica", "normal");
        doc.text("• 200+ DSA problems solved | Active problem solver", 22, y); y += 4.5;
        doc.text("• Oracle Cloud Certified - AI Foundations", 22, y); y += 4.5;
        doc.text("• Technical volunteer & web dev mentor at college fests", 22, y); y += 8;
        
        doc.setFontSize(8);
        doc.setTextColor(100, 110, 120);
        doc.text("Declaration: I hereby declare that the information provided is true and accurate.", 20, 275);
        doc.save("Gowthami_Resume.pdf");
      };
      
      const handleDownload = (e) => {
        e.preventDefault();
        generateResume();
      };
      
      if(btn) btn.addEventListener('click', handleDownload);
      if(topBtn) topBtn.addEventListener('click', handleDownload);
    })();
  </script>
</body>
</html>
