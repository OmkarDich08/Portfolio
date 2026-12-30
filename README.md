<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Omkar Dicholkar | Biomedical Engineering & Sports Biomechanics Portfolio</title>
  <style>
    :root {
      --primary: #0f2942;
      --accent: #1d6fa5;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    header {
      background: var(--primary);
      color: #fff;
      padding: 3.5rem 1.5rem;
      text-align: center;
    }
    header h1 { font-size: 2.3rem; margin-bottom: 0.4rem; letter-spacing: -0.5px; }
    header .subtitle { font-size: 1.1rem; color: #cbd5e1; max-width: 750px; margin: 0 auto 1.2rem; }
    .links a {
      display: inline-block;
      color: #fff;
      background: rgba(255,255,255,0.12);
      padding: 0.45rem 0.95rem;
      margin: 0.25rem;
      border-radius: 6px;
      text-decoration: none;
      font-size: 0.9rem;
      transition: background 0.2s;
    }
    .links a:hover { background: var(--accent); }
    main { max-width: 960px; margin: 2rem auto; padding: 0 1.25rem; }
    section { margin-bottom: 2.5rem; }
    h2 {
      font-size: 1.4rem;
      color: var(--primary);
      border-bottom: 2px solid var(--accent);
      padding-bottom: 0.35rem;
      margin-bottom: 1.1rem;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1.35rem;
      margin-bottom: 1rem;
      box-shadow: 0 1px 3px rgba(0,0,0,0.04);
    }
    .card h3 { color: var(--primary); font-size: 1.1rem; margin-bottom: 0.2rem; }
    .meta { font-size: 0.88rem; color: var(--muted); margin-bottom: 0.65rem; font-weight: 500; }
    ul { padding-left: 1.2rem; }
    li { margin-bottom: 0.4rem; }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1rem;
    }
    .tag {
      display: inline-block;
      background: #e0f2fe;
      color: #0369a1;
      font-size: 0.8rem;
      font-weight: 600;
      padding: 0.2rem 0.6rem;
      border-radius: 4px;
      margin: 0.2rem 0.2rem 0 0;
    }
    footer {
      text-align: center;
      padding: 2rem 1rem;
      color: var(--muted);
      font-size: 0.88rem;
      border-top: 1px solid var(--border);
    }
  </style>
</head>
<body>

<header>
  <h1>Omkar Dicholkar</h1>
  <p class="subtitle">Biomedical Engineer &amp; Sports Scientist | Optical Motion Capture, Human Biomechanics, Wearable Sensors &amp; Rehabilitation Technology</p>
  <div class="links">
    <a href="mailto:omi.dich001@gmail.com">Email</a>
    <a href="https://linkedin.com" target="_blank">LinkedIn</a>
    <a href="#projects">Research Projects</a>
    <a href="#education">Education</a>
  </div>
</header>

<main>
  <section id="about">
    <h2>Research Profile</h2>
    <div class="card">
      <p>
        Biomedical Engineer and Scientific Officer with over 10 years of instrumentation, clinical systems, and applied biomechanics experience, bridging medical hardware engineering with elite human performance science. Technical expertise spans <strong>3D optical motion capture (Qualisys AB)</strong>, <strong>3D medical volumetry</strong>, <strong>Robot Operating System (ROS)</strong>, and <strong>physiological data analytics (Python, SQL)</strong>. Currently advancing graduate training in <em>High Performance Sport: Strength &amp; Conditioning</em> (UCAM, Spain) following graduate biomedical engineering coursework at Ghent University, Belgium. Seeking <strong>Doctoral (PhD)</strong> or <strong>Research Engineer</strong> positions in Human Biomechanics, Wearable Sensor Validation, Rehabilitation Robotics, and Neuromuscular Performance.
      </p>
    </div>
  </section>

  <section id="skills">
    <h2>Technical &amp; Experimental Toolkit</h2>
    <div class="grid">
      <div class="card">
        <h3>Biomechanics &amp; Motion Capture</h3>
        <span class="tag">Qualisys AB Mocap</span>
        <span class="tag">3D Kinematics &amp; Kinetics</span>
        <span class="tag">Clinical Gait Analysis</span>
        <span class="tag">Sports Biomechanics</span>
      </div>
      <div class="card">
        <h3>Robotics &amp; Medical Imaging</h3>
        <span class="tag">Robot Operating System (ROS)</span>
        <span class="tag">Optical Sensors</span>
        <span class="tag">MYRIAN 3D Volumetry</span>
        <span class="tag">Cyclotron &amp; PET QA</span>
      </div>
      <div class="card">
        <h3>Analytics &amp; Quality Systems</h3>
        <span class="tag">Python</span>
        <span class="tag">SQL</span>
        <span class="tag">Lean Six Sigma (CSSGB)</span>
        <span class="tag">Protocol Standardization</span>
      </div>
    </div>
  </section>

  <section id="projects">
    <h2>Featured Applied &amp; Research Projects</h2>
    <div class="grid">
      <div class="card">
        <h3>3D Optical Motion Capture in Cricket Biomechanics</h3>
        <div class="meta">University of Mumbai Collaboration | Qualisys AB Systems</div>
        <p>Executed multi-camera spatial calibration, anatomical marker placement, and 3D kinematic data acquisition to analyze high-velocity bowling mechanics in competitive athletes.</p>
      </div>
      <div class="card">
        <h3>Clinical Gait Analysis Laboratory Operations</h3>
        <div class="meta">Jupiter Hospitals | Clinical Biomechanics</div>
        <p>Managed hardware calibration, sensor maintenance, and data quality assurance protocols for clinical pathological gait assessments.</p>
      </div>
      <div class="card">
        <h3>Fluid-Structure Kinematics via Optical Tracking</h3>
        <div class="meta">IIT Bombay (Hydroelectric Eng. Dept.)</div>
        <p>Supported experimental setup and 3D optical motion-capture tracking for buoyancy and dynamic displacement analysis.</p>
      </div>
      <div class="card">
        <h3>Predictive Reliability &amp; Medical Systems Analytics</h3>
        <div class="meta">Tata Memorial Centre (HBCHRC) | Scientific Officer</div>
        <p>Developed Python/SQL tracking workflows and Lean Six Sigma statistical models to optimize uptime across critical oncology and diagnostic instrumentation.</p>
      </div>
    </div>
  </section>

  <section id="experience">
    <h2>Research &amp; Engineering Experience</h2>
    <div class="card">
      <h3>Scientific Officer (SB) &amp; Biomedical Engineer</h3>
      <div class="meta">Homi Bhabha Cancer Hospital &amp; Research Centre (Tata Memorial Centre) | July 2022 – Present</div>
      <ul>
        <li>Delivered undergraduate lectures and practical lab instruction for 1st-year BSc Biomedical Sciences students.</li>
        <li>Applied Python, SQL, and Lean Six Sigma methodologies to model equipment reliability and predictive maintenance.</li>
        <li>Led technical validation, OEM demonstrations, and clinical training for diagnostic and therapeutic medical systems.</li>
      </ul>
    </div>
    <div class="card">
      <h3>Applications &amp; Imaging Engineer (3D Volumetry &amp; Radiopharmaceuticals)</h3>
      <div class="meta">Modi Medicare &amp; Nueclear Healthcare Ltd. | Nov 2019 – July 2022</div>
      <ul>
        <li>Trained clinicians on MYRIAN whole-body 3D volumetry workstations for quantitative anatomical reconstruction.</li>
        <li>Managed cyclotron production QA and regulatory compliance for 18-F FDG and 18-F PSMA PET imaging isotopes.</li>
      </ul>
    </div>
    <div class="card">
      <h3>Motion Capture &amp; Clinical Instrumentation Specialist</h3>
      <div class="meta">MedTech India | Feb 2019 – Nov 2019</div>
      <ul>
        <li>Provided technical execution for Qualisys AB optical motion-capture studies across university sports science and engineering labs.</li>
        <li>Maintained clinical gait analysis laboratories and authored technical performance reports.</li>
      </ul>
    </div>
  </section>

  <section id="education">
    <h2>Education</h2>
    <div class="card">
      <h3>Master in High Performance Sport: Strength &amp; Conditioning</h3>
      <div class="meta">UCAM Universidad Católica San Antonio de Murcia, Spain | Expected: April 2027</div>
      <p>Focus: Exercise Physiology, Neuromuscular Adaptation, Athlete Load Monitoring, and Applied Biomechanics.</p>
    </div>
    <div class="card">
      <h3>Graduate Coursework in MSc Biomedical Engineering</h3>
      <div class="meta">Ghent University, Belgium | Sept 2016 – Dec 2017</div>
      <p>Completed 1.5 years of graduate coursework in biomedical instrumentation, signal processing, and medical device design.</p>
    </div>
    <div class="card">
      <h3>Bachelor of Engineering (B.E.) in Biomedical Engineering</h3>
      <div class="meta">Vidyalankar Institute of Technology, University of Mumbai | 2011 – 2014</div>
    </div>
  </section>
</main>

<footer>
  &copy; 2026 Omkar Dicholkar &bull; Built for Doctoral &amp; Research Applications
</footer>

</body>
</html>
