<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kannan | Developer Profile</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #080b12;
    color: #ffffff;
    font-family: Arial, sans-serif;
    padding: 25px;
}

.container {
    max-width: 1000px;
    margin: auto;
}

nav {
    display: flex;
    justify-content: space-between;
    padding: 20px;
    background: #111827;
    border: 1px solid #263247;
    border-radius: 12px;
}

.logo {
    color: #00d4ff;
    font-size: 22px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 15px;
    font-size: 13px;
}

nav a:hover {
    color: #00d4ff;
}

.hero {
    text-align: center;
    padding: 70px 15px;
    background: linear-gradient(135deg, #101a32, #16102d);
    border: 1px solid #263247;
    border-radius: 15px;
    margin-top: 15px;
}

.hero h1 {
    font-size: 38px;
    margin: 15px 0;
}

.hero h1 span {
    color: #00d4ff;
}

.hero p {
    color: #aab4c5;
}

.typing {
    color: #00d4ff;
    margin-top: 20px;
    font-family: monospace;
    animation: blink 1s infinite;
}

@keyframes blink {
    50% {
        opacity: 0.3;
    }
}

section {
    background: #111827;
    border: 1px solid #263247;
    border-radius: 12px;
    padding: 25px;
    margin-top: 20px;
}

h2 {
    color: #00d4ff;
    margin-bottom: 20px;
    font-size: 21px;
}

.about-code {
    background: #080d18;
    padding: 20px;
    border-radius: 8px;
    color: #7dd3fc;
    line-height: 1.8;
    overflow-x: auto;
}

/* SKILLS */

.skills-category {
    background: #080d18;
    padding: 20px;
    border-radius: 10px;
    margin-bottom: 15px;
}

.skills-category h3 {
    margin-bottom: 15px;
    color: #00d4ff;
}

.skills-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
}

.skill {
    background: #172235;
    border: 1px solid #263b57;
    padding: 15px 8px;
    text-align: center;
    border-radius: 9px;
    transition: 0.3s;
}

.skill:hover {
    transform: translateY(-5px);
    border-color: #00d4ff;
    background: #1c304b;
}

.skill span {
    display: block;
    font-size: 24px;
    margin-bottom: 8px;
}

/* PROJECTS */

.projects {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
}

.project {
    background: #080d18;
    padding: 20px;
    border: 1px solid #263247;
    border-radius: 10px;
    transition: 0.3s;
}

.project:hover {
    transform: translateY(-5px);
    border-color: #00d4ff;
}

.project h3 {
    margin-bottom: 10px;
}

.project p {
    color: #aab4c5;
    font-size: 13px;
}

/* ANALYTICS */

.analytics {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
    text-align: center;
}

.stat {
    background: #080d18;
    padding: 20px;
    border-radius: 10px;
}

.stat h3 {
    color: #00d4ff;
    font-size: 28px;
}

/* CONTRIBUTION */

.snake {
    text-align: center;
    font-size: 35px;
    padding: 20px;
}

/* CONTACT */

.contact {
    text-align: center;
}

.contact a {
    display: inline-block;
    padding: 12px 20px;
    background: #172235;
    border: 1px solid #263b57;
    color: white;
    text-decoration: none;
    border-radius: 8px;
    margin: 5px;
}

.contact a:hover {
    border-color: #00d4ff;
    color: #00d4ff;
}

footer {
    text-align: center;
    padding: 30px;
    color: #00d4ff;
}

/* RESPONSIVE */

@media(max-width: 650px) {

    body {
        padding: 10px;
    }

    nav {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        margin-left: 0;
        margin-right: 10px;
    }

    .hero h1 {
        font-size: 27px;
    }

    .skills-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .projects {
        grid-template-columns: 1fr;
    }

    .analytics {
        grid-template-columns: 1fr;
    }
}

</style>
</head>

<body>

<div class="container">

<nav>
    <div class="logo">KANNAN.DEV</div>

    <div>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#stats">Stats</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<!-- HERO -->

<div class="hero">

    <p>WELCOME TO MY DIGITAL WORLD</p>

    <h1>KANNAN <span>RADHAKRISHNAN</span></h1>

    <p>Full Stack Developer | AI Enthusiast | CSE Student</p>

    <div class="typing">
        &gt; Turning ideas into applications_
    </div>

</div>

<!-- ABOUT -->

<section id="about">

    <h2>01 / ABOUT ME</h2>

    <div class="about-code">

        const kannan = {<br>
        &nbsp;&nbsp;role: "Full Stack Developer",<br>
        &nbsp;&nbsp;education: "CSE Student",<br>
        &nbsp;&nbsp;interests: ["Web Development", "AI"],<br>
        &nbsp;&nbsp;goal: "Build innovative applications"<br>
        };

    </div>

</section>

<!-- SKILLS -->

<section id="skills">

    <h2>02 / ⚡ MY SKILLS & TECHNOLOGIES</h2>

    <div class="skills-category">

        <h3>🌐 FRONTEND DEVELOPMENT</h3>

        <div class="skills-grid">

            <div class="skill"><span>🌐</span>HTML5</div>
            <div class="skill"><span>🎨</span>CSS3</div>
            <div class="skill"><span>🟨</span>JavaScript</div>
            <div class="skill"><span>⚛️</span>React.js</div>

        </div>

    </div>

    <div class="skills-category">

        <h3>⚙️ BACKEND DEVELOPMENT</h3>

        <div class="skills-grid">

            <div class="skill"><span>🟢</span>Node.js</div>
            <div class="skill"><span>🚀</span>Express.js</div>
            <div class="skill"><span>🔌</span>REST APIs</div>

        </div>

    </div>

    <div class="skills-category">

        <h3>🗄️ DATABASE</h3>

        <div class="skills-grid">

            <div class="skill"><span>🍃</span>MongoDB</div>
            <div class="skill"><span>🐬</span>MySQL</div>
            <div class="skill"><span>⚡</span>Supabase</div>

        </div>

    </div>

    <div class="skills-category">

        <h3>🛠️ DEVELOPMENT TOOLS</h3>

        <div class="skills-grid">

            <div class="skill"><span>🔧</span>Git</div>
            <div class="skill"><span>🐙</span>GitHub</div>
            <div class="skill"><span>💻</span>VS Code</div>
            <div class="skill"><span>🎨</span>Figma</div>

        </div>

    </div>

    <div class="skills-category">

        <h3>☁️ DEPLOYMENT</h3>

        <div class="skills-grid">

            <div class="skill"><span>▲</span>Vercel</div>
            <div class="skill"><span>☁️</span>Web Hosting</div>

        </div>

    </div>

</section>

<!-- PROJECTS -->

<section id="projects">

    <h2>03 / 🚀 PROJECT GALAXY</h2>

    <div class="projects">

        <div class="project">
            <h3>🛍️ Sri Krishna Textiles</h3>
            <p>E-commerce website</p>
        </div>

        <div class="project">
            <h3>📊 Work-Track</h3>
            <p>Employee attendance and payroll</p>
        </div>

        <div class="project">
            <h3>💜 Zyrolix</h3>
            <p>Freelance creative services</p>
        </div>

        <div class="project">
            <h3>🧠 MindMitra</h3>
            <p>Student wellbeing project</p>
        </div>

    </div>

</section>

<!-- ANALYTICS -->

<section id="stats">

    <h2>04 / 📊 GITHUB ANALYTICS</h2>

    <div class="analytics">

        <div class="stat">
            <h3>55+</h3>
            <p>Contributions*</p>
        </div>

        <div class="stat">
            <h3>6</h3>
            <p>Repositories*</p>
        </div>

        <div class="stat">
            <h3>2026</h3>
            <p>Activity</p>
        </div>

    </div>

</section>

<!-- SNAKE -->

<section>

    <h2>05 / 🐍 CONTRIBUTION SNAKE</h2>

    <div class="snake">
        🐍 🟩 🟩 🟩 🟩
    </div>

    <p style="text-align:center;color:#aaa">
        Animated contribution history
    </p>

</section>

<!-- CONTACT -->

<section id="contact" class="contact">

    <h2>06 / 🌐 LET'S CONNECT</h2>

    <a href="https://github.com/mkannanradhakrishnan">
        GitHub
    </a>

    <a href="https://zyrolix.vercel.app/">
        Portfolio
    </a>

    <a href="mailto:mradhakrishnan360@gmail.com">
        Email
    </a>

</section>

<footer>

    CODE · CREATE · INNOVATE

    <p style="font-size:12px;margin-top:10px;color:#777">
        © 2026 Kannan Radhakrishnan
    </p>

</footer>

</div>

</body>
</html>
