# portfolio<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tristan - Roblox Developer</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #0f0f0f;
            color: #d4d4d4;
            line-height: 1.6;
        }
        
        header {
            background: #1a1a1a;
            padding: 40px 20px;
            border-bottom: 1px solid #333;
        }
        
        .header-content {
            max-width: 1000px;
            margin: 0 auto;
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 5px;
            color: #fff;
            font-weight: 600;
        }
        
        .subtitle {
            color: #888;
            font-size: 1rem;
            margin-bottom: 15px;
        }
        
        .exp-tag {
            display: inline-block;
            background: #ff4444;
            color: white;
            padding: 5px 12px;
            border-radius: 3px;
            font-size: 0.9rem;
            font-weight: 500;
        }
        
        nav {
            background: #1a1a1a;
            border-bottom: 1px solid #333;
            padding: 0;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        nav ul {
            list-style: none;
            display: flex;
            max-width: 1000px;
            margin: 0 auto;
            padding: 0;
        }
        
        nav a {
            color: #b0b0b0;
            text-decoration: none;
            padding: 15px 20px;
            display: block;
            border-bottom: 2px solid transparent;
            transition: all 0.2s;
            font-size: 0.95rem;
        }
        
        nav a:hover {
            color: #ff4444;
            border-bottom-color: #ff4444;
        }
        
        .container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 40px 20px;
        }
        
        section {
            margin-bottom: 50px;
        }
        
        h2 {
            font-size: 1.8rem;
            margin-bottom: 25px;
            color: #fff;
            font-weight: 600;
            border-bottom: 2px solid #ff4444;
            padding-bottom: 10px;
        }
        
        .about-grid {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 30px;
            align-items: start;
        }
        
        .about-text p {
            margin-bottom: 15px;
            color: #b0b0b0;
        }
        
        .about-text p strong {
            color: #ff4444;
        }
        
        .quick-stats {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }
        
        .stat-item {
            background: #1a1a1a;
            padding: 15px;
            border-left: 3px solid #ff4444;
        }
        
        .stat-num {
            font-size: 1.4rem;
            color: #ff4444;
            font-weight: 600;
        }
        
        .stat-label {
            font-size: 0.85rem;
            color: #888;
            margin-top: 3px;
        }
        
        .expertise-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }
        
        .expertise-item {
            background: #1a1a1a;
            padding: 20px;
            border: 1px solid #333;
            border-radius: 4px;
        }
        
        .expertise-item h3 {
            color: #1e90ff;
            margin-bottom: 8px;
            font-size: 1.1rem;
        }
        
        .expertise-item p {
            color: #999;
            font-size: 0.95rem;
            line-height: 1.5;
        }
        
        .projects {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 20px;
        }
        
        .project {
            background: #1a1a1a;
            border: 1px solid #333;
            border-radius: 4px;
            overflow: hidden;
        }
        
        .project-img {
            width: 100%;
            height: 180px;
            background: #252525;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #666;
            font-size: 3rem;
        }
        
        .project-content {
            padding: 20px;
        }
        
        .project-title {
            color: #fff;
            margin-bottom: 5px;
            font-weight: 600;
            font-size: 1.05rem;
        }
        
        .project-date {
            color: #666;
            font-size: 0.85rem;
            margin-bottom: 10px;
        }
        
        .project-desc {
            color: #999;
            font-size: 0.9rem;
            line-height: 1.5;
        }
        
        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
        }
        
        .skill {
            background: #1a1a1a;
            padding: 8px 14px;
            border: 1px solid #1e90ff;
            color: #1e90ff;
            border-radius: 3px;
            font-size: 0.9rem;
        }
        
        .contact-boxes {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 25px;
        }
        
        .contact-box {
            background: #1a1a1a;
            padding: 25px;
            border: 1px solid #333;
            border-radius: 4px;
        }
        
        .contact-box h3 {
            color: #1e90ff;
            margin-bottom: 10px;
            font-size: 1.1rem;
        }
        
        .contact-box p {
            color: #b0b0b0;
            word-break: break-all;
            margin-bottom: 10px;
        }
        
        .contact-link {
            display: inline-block;
            background: #1e90ff;
            color: white;
            padding: 8px 16px;
            text-decoration: none;
            border-radius: 3px;
            font-size: 0.9rem;
            transition: background 0.2s;
        }
        
        .contact-link:hover {
            background: #0066cc;
        }
        
        footer {
            background: #1a1a1a;
            border-top: 1px solid #333;
            padding: 20px;
            text-align: center;
            color: #666;
            font-size: 0.85rem;
        }
        
        @media (max-width: 768px) {
            .about-grid {
                grid-template-columns: 1fr;
            }
            
            nav ul {
                flex-wrap: wrap;
            }
            
            h1 {
                font-size: 2rem;
            }
            
            .projects {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="header-content">
            <h1>Tristan</h1>
            <p class="subtitle">Roblox Developer — Code, Optimization, Bug Fixes</p>
            <span class="exp-tag">3+ Years Experience</span>
        </div>
    </header>
    

    
    <div class="container">
        <section id="about">
            <h2>About</h2>
            <div class="about-grid">
                <div class="about-text">
                    <p>I'm a Roblox developer with 3 years of experience building games and fixing code for other developers. I focus on <strong>clean code, solid performance, and actually getting things done</strong>.</p>
                    <p>Whether you need me to squash bugs, optimize your game, build new features, or just review your codebase, I can help. I write code that's readable and maintainable—stuff that won't cause problems down the line.</p>
                    <p>I've worked on everything from small indie games to larger projects with thousands of players. Looking to take on more commissions and help games run better.</p>
                </div>
                <div class="quick-stats">
                    <div class="stat-item">
                        <div class="stat-num">3+</div>
                        <div class="stat-label">years coding</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-num">50+</div>
                        <div class="stat-label">projects done</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-num">1000+</div>
                        <div class="stat-label">players supported</div>
                    </div>
                </div>
            </div>
        </section>
        
        <section id="expertise">
            <h2>What I Do</h2>
            <div class="expertise-grid">
                <div class="expertise-item">
                    <h3>Code Quality</h3>
                    <p>Write clean, well-organized Lua code. I focus on making things readable and easy to maintain for the future.</p>
                </div>
                <div class="expertise-item">
                    <h3>Bug Fixes</h3>
                    <p>Find and fix bugs fast. Whether it's a crash, memory leak, or something weird, I'll figure it out and get it working.</p>
                </div>
                <div class="expertise-item">
                    <h3>Performance</h3>
                    <p>Optimize your scripts and reduce lag. I've improved performance by up to 60% on projects I've worked on.</p>
                </div>
                <div class="expertise-item">
                    <h3>New Features</h3>
                    <p>Build new systems from scratch—admin panels, progression systems, game mechanics, whatever you need.</p>
                </div>
                <div class="expertise-item">
                    <h3>DataStores & APIs</h3>
                    <p>Handle saving player data properly, API integration, and making sure nothing breaks when scaling up.</p>
                </div>
                <div class="expertise-item">
                    <h3>Ongoing Support</h3>
                    <p>Available for long-term work. Bug fixes, updates, and keeping your game running smoothly.</p>
                </div>
            </div>
        </section>
        
        <section id="projects">
            <h2>Recent Work</h2>
            <p style="color: #888; margin-bottom: 20px;">Send me your project details and I can add screenshots or video clips here</p>
            <div class="projects">
                <div class="project">
                    <div class="project-img">📊</div>
                    <div class="project-content">
                        <div class="project-title">Multiplayer Optimization</div>
                        <div class="project-date">2024</div>
                        <div class="project-desc">Cut server lag in half by rewriting inefficient scripts and optimizing database queries. Game now handles 500+ players smoothly.</div>
                    </div>
                </div>
                
                <div class="project">
                    <div class="project-img">⚙️</div>
                    <div class="project-content">
                        <div class="project-title">Admin System Rebuild</div>
                        <div class="project-date">2023-2024</div>
                        <div class="project-desc">Built a complete admin system with permissions, logging, and commands. Clean code that's easy to add features to later.</div>
                    </div>
                </div>
                
                <div class="project">
                    <div class="project-img">📈</div>
                    <div class="project-content">
                        <div class="project-title">Progression System</div>
                        <div class="project-date">2023</div>
                        <div class="project-desc">Built player leveling, achievements, and rewards system. Handles tons of players without any slowdowns.</div>
                    </div>
                </div>
            </div>
        </section>
        
        <section id="skills">
            <h2>Skills</h2>
            <div class="skills">
                <span class="skill">Lua</span>
                <span class="skill">Roblox Studio</span>
                <span class="skill">OOP</span>
                <span class="skill">DataStores</span>
                <span class="skill">Debugging</span>
                <span class="skill">Performance Tuning</span>
                <span class="skill">Game Architecture</span>
                <span class="skill">API Integration</span>
                <span class="skill">Memory Optimization</span>
                <span class="skill">Networking</span>
            </div>
        </section>
        
        <section id="contact">
            <h2>Get in Touch</h2>
            <p style="color: #b0b0b0; margin-bottom: 20px;">Let me know what you're working on. I'm available for commissions and long-term work.</p>
            <div class="contact-boxes">
                <div class="contact-box">
                    <h3>Discord</h3>
                    <p>tristan.zzz</p>
                    <p style="font-size: 0.85rem; color: #666;">Usually fastest way to reach me</p>
                </div>
                <div class="contact-box">
                    <h3>Email</h3>
                    <p>tristerblister1@gmail.com</p>
                    <a href="mailto:tristerblister1@gmail.com" class="contact-link">Send Email</a>
                </div>
                <div class="contact-box">
                    <h3>Availability</h3>
                    <p>Open for commissions, available to start immediately for the right project.</p>
                </div>
            </div>
        </section>
    </div>
    
    <footer>
        <p>© 2024 Tristan. Built simple and straightforward.</p>
    </footer>
</body>
</html>
