
<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #080d1a;
  font-family: 'Courier New', monospace;
}

.banner {
  height: 220px;
  width: 100%;
  background: linear-gradient(135deg, #080d1a, #101c35, #080d1a);
  border: 1px solid #00eaff;
  border-radius: 15px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  position: relative;
  color: white;
}

.banner::before {
  content: "";
  position: absolute;
  width: 200%;
  height: 200%;
  background: repeating-linear-gradient(
    transparent 0px,
    transparent 49px,
    #00eaff15 50px
  );
  animation: scan 5s linear infinite;
}

h1 {
  font-size: clamp(24px, 5vw, 42px);
  color: #00eaff;
  text-shadow: 0 0 10px #00eaff,
               0 0 25px #008cff;
  animation: glow 2s infinite alternate;
  z-index: 1;
}

.subtitle {
  margin-top: 15px;
  color: #a8c7e8;
  font-size: 15px;
  z-index: 1;
}

.cursor {
  color: #00eaff;
  animation: blink 0.7s infinite;
}

.tech {
  margin-top: 20px;
  color: #00ffa6;
  letter-spacing: 5px;
  font-size: 12px;
  z-index: 1;
}

@keyframes glow {
  from { opacity: 0.7; }
  to {
    opacity: 1;
    text-shadow: 0 0 20px #00eaff,
                 0 0 40px #008cff;
  }
}

@keyframes blink {
  50% { opacity: 0; }
}

@keyframes scan {
  from { transform: translateY(0); }
  to { transform: translateY(50px); }
}
</style>
</head>
<body>

<div class="banner">
  <h1>Afonso/A.</h1>
  <div class="subtitle">
    &lt; Building the future with code /&gt;
    <span class="cursor">_</span>
  </div>
  <div class="tech">
    CODE • CREATE • INNOVATE
  </div>
</div>

</body>
</html>


👋 Hey, I'm Aponsosponsasponsos!
💻 Aspiring Developer | Python | JavaScript | HTML | CSS

Welcome to my GitHub profile! 🚀

I'm passionate about technology, programming and creating projects. I'm constantly learning new skills, exploring different technologies and improving my coding abilities.

🛠️ Languages & Technologies

<p align="left">
<img src="https://skillicons.dev/icons?i=python,js,html,css" />
</p>

📊 GitHub Statistics

<p align="center">
<img src="https://github-readme-stats.vercel.app/api?username=Aponsosponsasponsos&show_icons=true&theme=tokyonight&hide_border=true" />
</p>

<p align="center">
<img src="https://github-readme-streak-stats.herokuapp.com/?user=Aponsosponsasponsos&theme=tokyonight&hide_border=true" />
</p>

🌱 Currently Learning
Python
JavaScript
HTML & CSS
Web Development
🎯 My Goals
Build interesting projects.
Improve my programming skills.
Learn new technologies.
Become a better developer.
⚡ Fun Fact

I believe every expert was once a beginner. Keep coding! 💙

<p align="center">
⭐ Thanks for visiting my profile! ⭐
</p>
