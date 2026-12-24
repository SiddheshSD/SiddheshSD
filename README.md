from pathlib import Path
p=Path("/mnt/data/README_new.md")
content = r'''<div align="center">

<!-- Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:264653,50:2a9d8f,100:e76f51&height=190&section=header&text=Siddhesh%20Dicholkar&fontSize=42&fontColor=ffffff&fontAlignY=38&animation=fadeIn" width="100%" alt="Siddhesh Dicholkar header"/>

<p>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=2A9D8F&center=true&vCenter=true&width=650&lines=Computer+Engineering+Student;Full+Stack+Web+%26+App+Developer;AI+%26+Machine+Learning+Enthusiast;Team+Lead+%7C+UptoSkill;Building+projects+that+solve+real+problems" alt="Typing introduction"/>
</p>

<p>
  <img src="https://komarev.com/ghpvc/?username=SiddheshSD&label=PROFILE%20VIEWS&color=e76f51&style=for-the-badge" alt="Profile views"/>
  <img src="https://img.shields.io/github/followers/SiddheshSD?label=FOLLOWERS&style=for-the-badge&color=2a9d8f" alt="GitHub followers"/>
</p>

</div>

---

## 👋 About Me

I'm **Siddhesh Dicholkar**, a final-year Computer Engineering student who enjoys turning ideas into practical web, mobile, and AI-powered applications. I like exploring new technologies, building things hands-on, and learning by solving real-world problems.

- 🎓 Final-year Computer Engineering student
- 💻 Interested in Full Stack Development and application development
- 🤖 Exploring Artificial Intelligence, Machine Learning, and Generative AI
- 🧑‍💼 Team Lead at **UptoSkill**, leading a team of 30 interns
- 🚀 SIH 2025 finalist
- 🧩 Problem solver, quick learner, and technology enthusiast

---

## 🚀 Things I've Built

Here are some projects I've worked on across web development, AI, and IoT.

| Project | What it does |
|---|---|
| **SNARP** | Worked on a real-world project during my UptoSkill internship, collaborating with and leading a team of interns. |
| **Gesture Control System** | Uses Python, OpenCV, and MediaPipe to control system actions through hand gestures. |
| **Assignment Manager App** | Android application to help manage and organize academic assignments. |
| **IoT Home Automation** | ESP32-based project to control home appliances. |
| **Wireless Remote Car** | Built an ESP32-based remote-controlled car using an L298N motor driver. |
| **3D Pac-Man** | A 3D Pac-Man game developed using Unity. |

---

## 🧰 My Toolbox

<p align="center">
  <strong>Languages & Web Development</strong><br/><br/>
  <img src="https://skillicons.dev/icons?i=python,js,ts,html,css,react,nextjs,nodejs,express&perline=9" alt="Languages and web development tools"/>
</p>

<p align="center">
  <strong>Databases & Backend</strong><br/><br/>
  <img src="https://skillicons.dev/icons?i=mongodb,mysql,firebase,flask&perline=8" alt="Databases and backend tools"/>
</p>

<p align="center">
  <strong>AI / ML & Computer Vision</strong><br/><br/>
  <img src="https://skillicons.dev/icons?i=tensorflow,pytorch,opencv&perline=8" alt="AI and machine learning tools"/>
</p>

<p align="center">
  <strong>Tools & Platforms</strong><br/><br/>
  <img src="https://skillicons.dev/icons?i=git,github,vscode,docker,linux,postman,figma,arduino&perline=8" alt="Developer tools and platforms"/>
</p>

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=SiddheshSD&show_icons=true&theme=default&hide_border=true&bg_color=F6EFE3&title_color=E76F51&icon_color=2A9D8F&text_color=264653" alt="Siddhesh's GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SiddheshSD&layout=compact&langs_count=8&theme=default&hide_border=true&bg_color=F6EFE3&title_color=E76F51&text_color=264653" alt="Most used languages"/>

<br/>

<img src="https://streak-stats.demolab.com?user=SiddheshSD&theme=default&hide_border=true&background=F6EFE3&ring=E76F51&fire=F4A261&currStreakLabel=E76F51&sideLabels=2A9D8F&dates=6B5A48" alt="GitHub contribution streak"/>

</div>

---

## 📈 Contribution Graph

<div align="center">

[![Siddhesh's Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=SiddheshSD&bg_color=f6efe3&color=264653&line=e76f51&point=2a9d8f&area=true&hide_border=true)](https://github.com/SiddheshSD)

</div>

---

## 🤝 Let's Connect

<div align="center">

<a href="https://github.com/SiddheshSD">
  <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>
<a href="https://www.linkedin.com/in/siddhesh-dicholkar">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:SiddheshDicholkar2005@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://www.instagram.com/siddhesh_005/">
  <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/>
</a>

</div>

---

<div align="center">

*Always building. Always learning. Always improving.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:264653,50:2a9d8f,100:e76f51&height=90&section=footer" width="100%" alt="Footer wave"/>

</div>
'''
p.write_text(content, encoding="utf-8")
print(p, p.stat().st_size)
