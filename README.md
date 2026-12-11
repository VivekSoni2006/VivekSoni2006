````markdown
<div align="center">

<!-- ============ BANNER (light/dark responsive) ============ -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:FF69B4,100:EF93C4&height=220&section=header&text=&fontSize=0&animation=fadeIn">
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,100:EF93C4&height=220&section=header&text=&fontSize=0&animation=fadeIn">
  <img alt="Banner" src="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,100:EF93C4&height=220&section=header&text=&fontSize=0&animation=fadeIn" width="100%">
</picture>

<!-- ============ TITLE ============ -->
<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=34&duration=2500&pause=1000&color=EF93C4&center=true&vCenter=true&width=700&lines=Hey+there%2C+I'm+%5BYOUR_NAME%5D+%F0%9F%91%8B" alt="Hey there, I'm [YOUR_NAME]">
</h1>

<!-- ============ ANIMATED TYPING TEXT ============ -->
<a href="https://github.com/[YOUR_USERNAME]">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=1000&color=FF69B4&center=true&vCenter=true&multiline=false&width=600&lines=%5BYOUR_ROLE%5D;%5BYOUR_PASSION%5D;%5BYOUR_CURRENT_FOCUS%5D;Building+things+that+matter+%E2%9C%A8" alt="Typing SVG">
</a>

<br><br>

<!-- ============ BADGES ============ -->
<p align="center">
  <a href="https://github.com/[YOUR_USERNAME]?tab=followers">
    <img src="https://img.shields.io/github/followers/[YOUR_USERNAME]?style=for-the-badge&logo=github&logoColor=white&color=EF93C4&labelColor=2b2b2b" alt="Followers">
  </a>
  <a href="https://github.com/[YOUR_USERNAME]?tab=repositories">
    <img src="https://img.shields.io/github/stars/[YOUR_USERNAME]?style=for-the-badge&logo=github&logoColor=white&color=F8BBD0&labelColor=2b2b2b" alt="Stars">
  </a>
  <img src="https://komarev.com/ghpvc/?username=[YOUR_USERNAME]&style=for-the-badge&color=FF69B4&label=PROFILE+VIEWS" alt="Profile Views">
</p>

<br>

<!-- ============ ABOUT ME ============ -->
<h2 align="center">✨ About Me ✨</h2>

<table align="center" width="100%" border="0" cellspacing="0" cellpadding="12">
  <tr>
    <td width="65%" valign="middle" align="left">
      <p>
        👩‍💻 I'm a <b>[YOUR_ROLE]</b> based in <b>[YOUR_LOCATION]</b>.<br><br>
        🔭 Currently working on <b>[YOUR_CURRENT_PROJECT]</b>.<br><br>
        🌱 Currently learning <b>[YOUR_LEARNING_TOPIC]</b>.<br><br>
        🤝 Open to collaborating on <b>[YOUR_COLLAB_INTERESTS]</b>.<br><br>
        💬 Ask me about <b>[YOUR_EXPERTISE]</b>.<br><br>
        ⚡ Fun fact: <b>[YOUR_FUN_FACT]</b>.
      </p>
    </td>
    <td width="35%" valign="middle" align="center">
      <img src="[YOUR_IMAGE_OR_GIF_URL]" alt="About me" width="100%" style="border-radius: 16px;">
    </td>
  </tr>
</table>

<br>

<!-- ============ TECH STACK ============ -->
<h2 align="center">🛠️ Tech Stack 🛠️</h2>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=[YOUR_ICONS_COMMA_SEPARATED]&perline=8&theme=dark" alt="Tech Stack">
  </a>
</p>

<!-- Example icons: js,ts,react,nextjs,nodejs,python,java,html,css,tailwind,git,github,docker,aws,mongodb,postgres,figma,vscode -->

<br>

<!-- ============ GITHUB STATS ============ -->
<h2 align="center">📊 GitHub Stats 📊</h2>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=[YOUR_USERNAME]&theme=default&hide_border=true&background=00000000&ring=EF93C4&fire=FF69B4&currStreakLabel=EF93C4&sideLabels=F8BBD0&currStreakNum=FF69B4&sideNums=FF69B4&dates=F8BBD0&stroke=EF93C4" alt="GitHub Streak" width="85%">
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=[YOUR_USERNAME]&bg_color=00000000&color=EF93C4&line=FF69B4&point=F8BBD0&area=true&area_color=EF93C4&hide_border=true&radius=10" alt="Activity Graph" width="95%">
</p>

<br>

<!-- ============ CONTRIBUTION SNAKE ============ -->
<h2 align="center">🐍 Contribution Snake 🐍</h2>

<!--
  ┌──────────────────────────────────────────────────────────────┐
  │  GITHUB ACTION SETUP                                         │
  │  Create the file: .github/workflows/snake.yml                │
  │                                                              │
  │  name: Generate Snake Animation                              │
  │  on:                                                         │
  │    schedule:                                                 │
  │      - cron: "0 */12 * * *"                                  │
  │    workflow_dispatch:                                        │
  │    push:                                                     │
  │      branches: [ main ]                                      │
  │  permissions:                                                │
  │    contents: write                                           │
  │  jobs:                                                       │
  │    generate:                                                 │
  │      runs-on: ubuntu-latest                                  │
  │      steps:                                                  │
  │        - uses: Platane/snk/svg-only@v3                       │
  │          with:                                               │
  │            github_user_name: ${{ github.repository_owner }}  │
  │            outputs: |                                        │
  │              dist/github-snake.svg                           │
  │              dist/github-snake-dark.svg?palette=github-dark  │
  │        - uses: crazy-max/ghaction-github-pages@v3.1.0        │
  │          with:                                               │
  │            target_branch: output                             │
  │            build_dir: dist                                   │
  │          env:                                                │
  │            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}         │
  └──────────────────────────────────────────────────────────────┘
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-snake.svg">
  <img alt="Contribution Snake" src="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-snake.svg" width="95%">
</picture>

<br><br>

<!-- ============ CONNECT ============ -->
<h2 align="center">💌 Let's Connect 💌</h2>

<p align="center">
  <a href="https://linkedin.com/in/[YOUR_LINKEDIN_USERNAME]">
    <img src="https://img.shields.io/badge/LinkedIn-EF93C4?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://x.com/[YOUR_X_USERNAME]">
    <img src="https://img.shields.io/badge/X-FF69B4?style=for-the-badge&logo=x&logoColor=white" alt="X">
  </a>
  <a href="https://instagram.com/[YOUR_INSTAGRAM_USERNAME]">
    <img src="https://img.shields.io/badge/Instagram-F8BBD0?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram">
  </a>
  <a href="https://tiktok.com/@[YOUR_TIKTOK_USERNAME]">
    <img src="https://img.shields.io/badge/TikTok-EF93C4?style=for-the-badge&logo=tiktok&logoColor=white" alt="TikTok">
  </a>
  <a href="https://youtube.com/@[YOUR_YOUTUBE_HANDLE]">
    <img src="https://img.shields.io/badge/YouTube-FF69B4?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube">
  </a>
  <a href="mailto:[YOUR_EMAIL]">
    <img src="https://img.shields.io/badge/Email-F8BBD0?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
</p>

<br>

<p align="center">
  <i>💖 Thanks for stopping by, have a wonderful day! 💖</i>
</p>

<!-- ============ FOOTER ============ -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,100:FF69B4&height=140&section=footer&animation=fadeIn">
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,100:EF93C4&height=140&section=footer&animation=fadeIn">
  <img alt="Footer" src="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,100:EF93C4&height=140&section=footer&animation=fadeIn" width="100%">
</picture>

</div>
````
