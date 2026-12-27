# FatiMaison
Confiance 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #0f172a;
            color: white;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 25px 10%;
            background: #111c32;
        }

        .logo {
            color: #38bdf8;
            font-size: 25px;
            font-weight: bold;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
        }

        nav a:hover {
            color: #38bdf8;
        }

        section {
            padding: 80px 10%;
        }

        .hero {
            min-height: 80vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .hero h1 {
            font-size: 50px;
            margin-bottom: 15px;
        }

        .hero h1 span {
            color: #38bdf8;
        }

        .hero p {
            color: #cbd5e1;
            font-size: 18px;
            line-height: 1.7;
        }

        .btn {
            display: inline-block;
            margin-top: 25px;
            padding: 13px 25px;
            background: #38bdf8;
            color: #0f172a;
            text-decoration: none;
            border-radius: 8px;
            font-weight: bold;
            width: fit-content;
        }

        h2 {
            color: #38bdf8;
            margin-bottom: 25px;
            font-size: 32px;
        }

        .skills, .projects {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
        }

        .card {
            background: #1e293b;
            padding: 25px;
            border-radius: 12px;
            flex: 1 1 220px;
        }

        .card h3 {
            margin-bottom: 12px;
            color: #38bdf8;
        }

        .card p {
            color: #cbd5e1;
            line-height: 1.6;
        }

        #contact p {
            margin: 12px 0;
        }

        footer {
            text-align: center;
            padding: 25px;
            background: #111c32;
            color: #94a3b8;
        }

        @media(max-width: 600px) {
            header {
                flex-direction: column;
                gap: 20px;
            }

            nav a {
                margin: 0 7px;
                font-size: 14px;
            }

            .hero h1 {
                font-size: 36px;
            }
        }
    </style>
</head>

<body>

<header>
    <div class="logo">MyPortfolio.</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero" id="home">
    <h1>Hello, I'm <span>Your Name</span></h1>
    <p>
        I'm a passionate Web Developer who loves
        creating beautiful and modern websites.
    </p>
    <a href="#projects" class="btn">View My Work</a>
</section>

<section id="about">
    <h2>About Me</h2>
    <p>
        Hello! I'm [Your Name]. I'm passionate about
        technology, creativity, and web development.
        I enjoy learning new skills and building
        amazing digital experiences.
    </p>
</section>

<section id="skills">
    <h2>My Skills</h2>
    <div class="skills">
        <div class="card"><h3>HTML</h3><p>Website structure</p></div>
        <div class="card"><h3>CSS</h3><p>Modern website design</p></div>
        <div class="card"><h3>JavaScript</h3><p>Interactive websites</p></div>
        <div class="card"><h3>UI Design</h3><p>Creative interfaces</p></div>
    </div>
</section>

<section id="projects">
    <h2>My Projects</h2>
    <div class="projects">
        <div class="card">
            <h3>Project One</h3>
            <p>My first creative website project.</p>
        </div>

        <div class="card">
            <h3>Project Two</h3>
            <p>A modern and responsive web application.</p>
        </div>

        <div class="card">
            <h3>Project Three</h3>
            <p>A creative personal design project.</p>
        </div>
    </div>
</section>

<section id="contact">
    <h2>Contact Me</h2>
    <p>Email: your@email.com</p>
    <p>Phone: +212 XXX XXX XXX</p>
    <a href="mailto:your@email.com" class="btn">
        Send Me an Email
    </a>
</section>

<footer>
    <p>© 2026 My Portfolio. All Rights Reserved.</p>
</footer>

</body>
</html>
