<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff5f6d,100:ffc371&height=210&section=header&text=Sourabh%20Kumar&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%20%2F%20ML%20%C2%B7%20Backend%20Development%20%C2%B7%20Computer%20Vision&descSize=18&descAlignY=56" width="100%"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=FF7A59&center=true&vCenter=true&width=680&lines=Final-year+Computer+Science+student+%F0%9F%8E%93;I+build+AI+systems+%E2%80%94+and+the+backends+behind+them;Python+%C2%B7+FastAPI+%C2%B7+Computer+Vision+%C2%B7+Edge+AI;Led+DriverGuard+%C2%B7+Backend+dev+on+OceanCred" alt="Typing intro"/>
</p>

<p align="center">
  <a href="https://linkedin.com/in/sourabh-kumar823"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://leetcode.com/u/krsourabh823"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black"/></a>
  <a href="mailto:sourabh1122334455@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=Sourabh-kr823&style=for-the-badge&color=ff7a59&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

<br/>

## 👋 About Me

```python
class Sourabh:
    education = "B.E. Computer Science · Class of 2027 · CGPA 7.85"
    location  = "Bengaluru, India"
    focus     = ["Computer Vision", "Edge AI", "Backend APIs", "Model Evaluation"]
    stack     = ["Python", "FastAPI", "Flask", "SQLAlchemy", "Celery", "YOLO", "OpenCV"]
    learning  = ["LLMs", "RAG", "Embeddings", "DSA"]

    def motto(self):
        return "Build it end to end, then measure if it's actually good."
```

<br/>

## 🚀 Featured Projects

<table>
<tr>
<td width="62%" valign="top">

### 🚗 [DriverGuard](https://github.com/Sourabh-kr823/DriverGuard) &nbsp;<sub>· AI / Edge AI</sub>

**Watches the driver and the road at the same time — on a Raspberry Pi 5, with no GPU.**

- 👁️ Drowsiness, yawning and distraction from **MediaPipe** face landmarks (EAR, MAR, head pose)
- 🕳️ Pothole detection with **YOLO11-nano**, exported to **NCNN** for the Pi's CPU
- ⚖️ Both fused with GPS speed into **one risk level** that drives buzzer and voice alerts
- 📊 Live **Flask + Socket.IO** dashboard with GPS hazard map and SQLite event log
- 👥 Final-year team project (4 members) — I **led the team** and built the **road-hazard pipeline**: dataset preparation, YOLO11 training, evaluation and edge deployment

</td>
<td width="38%" valign="top" align="center">

<br/>

<img src="https://img.shields.io/badge/mAP%400.5-59.5%25-ff5f6d?style=for-the-badge"/><br/>
<sub>held-out Indian road test set</sub>

<br/><br/>

<img src="https://img.shields.io/badge/Road%20model-~51%20ms%2Fframe-ff8a5c?style=for-the-badge"/><br/>
<sub>Raspberry Pi 5 CPU, no accelerator</sub>

<br/><br/>

<img src="https://img.shields.io/badge/Training%20data-11.6k%20images-ffb04f?style=for-the-badge"/><br/>
<sub>merged from 3 datasets</sub>

<br/><br/>

<a href="https://github.com/Sourabh-kr823/DriverGuard"><img src="https://img.shields.io/badge/View%20Repo-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

</td>
</tr>
</table>

<table>
<tr>
<td width="62%" valign="top">

### 🌊 [OceanCred](https://github.com/Sourabh-kr823/OceanCred) &nbsp;<sub>· Backend / AI</sub>

**Turns ocean waste collected by fishermen into credits that companies buy in live auctions.**

- 📸 Fishermen photograph collected waste; **Gemini 2.5 Flash** vision checks it is real waste and estimates its type and weight
- 🔨 Companies bid in **live WebSocket auctions**; every bid is validated (minimum price, highest bid, wallet balance)
- ⏱️ **Celery + Redis** jobs close expired auctions, split payouts (90% fisherman / 10% platform) and send PDF invoices, emails and push alerts — closing is safe to run twice, so nobody is paid twice
- 🔐 **JWT** auth with three roles (admin, company, fisherman), **SQLAlchemy** models, **pytest** suite, **Docker Compose**
- 👥 Team project — I built most of the **backend**: FastAPI API, auctions, background jobs and tests

</td>
<td width="38%" valign="top" align="center">

<br/>

<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/><br/>
<sub>REST + WebSocket API</sub>

<br/><br/>

<img src="https://img.shields.io/badge/Gemini-Vision-ff8a5c?style=for-the-badge&logo=googlegemini&logoColor=white"/><br/>
<sub>AI check on every upload</sub>

<br/><br/>

<img src="https://img.shields.io/badge/Celery%20%2B%20Redis-Background%20jobs-ffb04f?style=for-the-badge"/><br/>
<sub>scheduled and retried tasks</sub>

<br/><br/>

<a href="https://github.com/Sourabh-kr823/OceanCred"><img src="https://img.shields.io/badge/View%20Repo-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

</td>
</tr>
</table>

<br/>

## 🛠️ Tech Stack

<table align="center">
<tr>
<td align="center" width="150"><b>Languages</b></td>
<td><img src="https://skillicons.dev/icons?i=python,cpp,c,js,dart" /></td>
</tr>
<tr>
<td align="center"><b>AI / ML</b></td>
<td><img src="https://skillicons.dev/icons?i=pytorch,opencv" />&nbsp;
<img src="https://img.shields.io/badge/YOLO11-111F68?style=for-the-badge&logo=ultralytics&logoColor=white" height="40"/>
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white" height="40"/>
<img src="https://img.shields.io/badge/Gemini%20API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" height="40"/></td>
</tr>
<tr>
<td align="center"><b>Backend</b></td>
<td><img src="https://skillicons.dev/icons?i=fastapi,flask,django,redis" />&nbsp;
<img src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white" height="40"/>
<img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" height="40"/></td>
</tr>
<tr>
<td align="center"><b>Databases</b></td>
<td><img src="https://skillicons.dev/icons?i=mysql,sqlite" /></td>
</tr>
<tr>
<td align="center"><b>Hardware & Tools</b></td>
<td><img src="https://skillicons.dev/icons?i=raspberrypi,arduino,linux,docker,git,github,vscode" /></td>
</tr>
</table>

<br/>

## 🔭 What I'm Working On

| | Focus | Goal |
|:-:|---|---|
| ✅ | **DriverGuard** | Deployed on Raspberry Pi 5 with NoIR camera, GPS and buzzer |
| ✅ | **OceanCred** | Background jobs with Celery + Redis, tests for bidding and auctions |
| 🟢 | **DriverGuard evaluation** | Measure drowsiness precision / recall on labelled video |
| 🔵 | **LLMs** | Prompting, embeddings, RAG and evaluating LLM output |
| 🔵 | **DSA** | Sharpening problem-solving on LeetCode |

<br/>

## 📌 Other Projects

<table>
<tr>
<td width="50%" valign="top" align="center">
<h3>🦿</h3>
<b>Smart Pedal Monitoring System</b><br/>
<sub>Arduino-based physiotherapy leg-exercise automation</sub><br/><br/>
<img src="https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white"/>
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black"/>
</td>
<td width="50%" valign="top" align="center">
<h3>💬</h3>
<b>WhatsApp Clone</b><br/>
<sub>Mobile messaging app clone</sub><br/><br/>
<img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white"/>
</td>
</tr>
</table>

<br/>

## 📈 GitHub Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Sourabh-kr823&theme=dark&hide_border=true&background=0D1117&ring=FF7A59&fire=FFC371&currStreakLabel=FF7A59&sideLabels=FFC371&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8B949E" alt="GitHub streak"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff5f6d,100:ffc371&height=120&section=footer" width="100%"/>
