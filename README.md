<!-- ANIMATED HEADER -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00C6FF,50:7B2FF7,100:9D50BB&height=200&section=header&text=KANAK%20SONI&fontSize=55&fontColor=ffffff&fontAlignY=38&desc=Java%20Full%20Stack%20Developer&descAlignY=60&animation=twinkling"/>

<!-- TYPING ANIMATION -->

<a href="https://git.io/typing-svg">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2500&pause=900&color=00C6FF&center=true&vCenter=true&width=650&lines=Java+Full+Stack+Developer;Backend+Developer;Spring+Boot+Enthusiast;Building+Scalable+Web+Applications;Always+Learning+New+Technologies" alt="Typing SVG"/>
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=kanak8148&label=PROFILE+VIEWS&color=7B2FF7&style=for-the-badge" />

</div>

---

<!-- ABOUT ME -->

## 💫 About Me

```yaml
Name: Kanak Soni
Role: Java Full Stack Developer
Primary_Language: Java
Backend: Spring Boot
Frontend: Angular
Database: MySQL, MongoDB
Currently_Learning: Spring AI & Generative AI
Goal: Building innovative software solutions
```

---

<!-- TECH STACK -->

## ⚡ Tech Stack & Tools

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,hibernate,mysql,mongodb,angular,html,css,js,bootstrap,git,github,maven,docker,postman&theme=dark&perline=7"/>

</div>

---

<!-- CURRENTLY WORKING -->

## 🚀 What I'm Currently Working On

- 🔭 Developing Java Full Stack applications.
- 🌱 Exploring Spring AI and Generative AI.
- 🧠 Learning Vector Databases and AI Agent Workflows.
- 💻 Improving problem-solving and backend development skills.

---

<!-- PROJECTS -->

## 💻 Featured Projects

| Project | Technologies |
|---|---|
| Online Result System | Angular, Spring Boot, MySQL |
| E-Commerce Application | Java, JSP, Servlet, MySQL |
| Spring AI Chatbot POC | Spring AI, Neo4j, Qdrant |

---

<!-- GITHUB STATS -->

## 📊 GitHub Statistics

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=kanak8148&show_icons=true&theme=tokyonight&hide_border=true&title_color=00C6FF&icon_color=9D50BB&bg_color=0D1117"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kanak8148&
name: Generate Snake Animation

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Generate snake SVG
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark

      - name: Push SVG to output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
