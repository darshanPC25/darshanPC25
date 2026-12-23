<picture>
  <source media="(max-width: 600px)" srcset="./assets/header-mobile.svg">
  <img alt="Paridarshan Sahoo. Software Engineer and Java Backend Developer. B.Tech CSE, Data Science, class of 2026. Open to opportunities." src="./assets/header.svg" width="100%">
</picture>

## `~/about-me`

I'm Paridarshan Sahoo, a Java backend developer with a B.Tech in Computer Science and Engineering (Data Science).

I build REST APIs and microservices with Spring Boot. The parts I enjoy most are designing the database, keeping services consistent when something fails, and working out how a system should scale. I'm interested in backend engineering, distributed systems, system design and problem-solving.

## `~/current-focus`

<picture>
  <source media="(max-width: 600px)" srcset="./assets/focus-mobile.svg">
  <img alt="Currently working on: Java backend development, Spring Boot and microservices, data structures and algorithms, system design, distributed systems." src="./assets/focus.svg" width="100%">
</picture>

## `~/tech-stack`

<table>
  <tr>
    <td><b>Programming Languages</b></td>
    <td>
      <img alt="Java" src="https://img.shields.io/badge/Java-21262D?style=flat-square&amp;logo=openjdk&amp;logoColor=D97757">
      <img alt="Python" src="https://img.shields.io/badge/Python-21262D?style=flat-square&amp;logo=python&amp;logoColor=D97757">
      <img alt="SQL" src="https://img.shields.io/badge/SQL-21262D?style=flat-square">
    </td>
  </tr>
  <tr>
    <td><b>Backend Development</b></td>
    <td>
      <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-21262D?style=flat-square&amp;logo=springboot&amp;logoColor=D97757">
      <img alt="REST APIs" src="https://img.shields.io/badge/REST_APIs-21262D?style=flat-square">
      <img alt="Microservices" src="https://img.shields.io/badge/Microservices-21262D?style=flat-square">
      <img alt="WebSocket" src="https://img.shields.io/badge/WebSocket-21262D?style=flat-square">
      <img alt="JWT Authentication" src="https://img.shields.io/badge/JWT_Authentication-21262D?style=flat-square&amp;logo=jsonwebtokens&amp;logoColor=D97757">
    </td>
  </tr>
  <tr>
    <td><b>Databases</b></td>
    <td>
      <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-21262D?style=flat-square&amp;logo=postgresql&amp;logoColor=D97757">
      <img alt="PostGIS" src="https://img.shields.io/badge/PostGIS-21262D?style=flat-square">
      <img alt="Redis" src="https://img.shields.io/badge/Redis-21262D?style=flat-square&amp;logo=redis&amp;logoColor=D97757">
    </td>
  </tr>
  <tr>
    <td><b>DevOps &amp; Cloud</b></td>
    <td>
      <img alt="Docker" src="https://img.shields.io/badge/Docker-21262D?style=flat-square&amp;logo=docker&amp;logoColor=D97757">
      <img alt="Apache Kafka" src="https://img.shields.io/badge/Apache_Kafka-21262D?style=flat-square&amp;logo=apachekafka&amp;logoColor=D97757">
      <img alt="Linux (Debian)" src="https://img.shields.io/badge/Linux_%28Debian%29-21262D?style=flat-square&amp;logo=debian&amp;logoColor=D97757">
      <img alt="AWS EC2" src="https://img.shields.io/badge/AWS_EC2-21262D?style=flat-square">
      <img alt="AWS S3" src="https://img.shields.io/badge/AWS_S3-21262D?style=flat-square">
    </td>
  </tr>
  <tr>
    <td><b>Developer Tools</b></td>
    <td>
      <img alt="Git" src="https://img.shields.io/badge/Git-21262D?style=flat-square&amp;logo=git&amp;logoColor=D97757">
      <img alt="GitHub" src="https://img.shields.io/badge/GitHub-21262D?style=flat-square&amp;logo=github&amp;logoColor=D97757">
      <img alt="Postman" src="https://img.shields.io/badge/Postman-21262D?style=flat-square&amp;logo=postman&amp;logoColor=D97757">
    </td>
  </tr>
  <tr>
    <td><b>Core Concepts</b></td>
    <td>
      <img alt="Data Structures and Algorithms" src="https://img.shields.io/badge/Data_Structures_and_Algorithms-21262D?style=flat-square">
      <img alt="Object-Oriented Programming" src="https://img.shields.io/badge/Object--Oriented_Programming-21262D?style=flat-square">
      <img alt="Distributed Systems" src="https://img.shields.io/badge/Distributed_Systems-21262D?style=flat-square">
      <img alt="System Design" src="https://img.shields.io/badge/System_Design-21262D?style=flat-square">
    </td>
  </tr>
</table>

## `~/featured-projects`

<table width="100%">
  <tr>
    <td width="1000">
      <h3>darshanPay: Payment Processing System</h3>
      <p>A distributed payment platform inspired by real-world payment gateways, split into account, transaction and notification services with a web frontend.</p>
      <p>
        <img alt="Java" src="https://img.shields.io/badge/Java-21262D?style=flat-square&amp;logo=openjdk&amp;logoColor=D97757">
        <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-21262D?style=flat-square&amp;logo=springboot&amp;logoColor=D97757">
        <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-21262D?style=flat-square&amp;logo=postgresql&amp;logoColor=D97757">
        <img alt="Redis" src="https://img.shields.io/badge/Redis-21262D?style=flat-square&amp;logo=redis&amp;logoColor=D97757">
        <img alt="Kafka" src="https://img.shields.io/badge/Kafka-21262D?style=flat-square&amp;logo=apachekafka&amp;logoColor=D97757">
        <img alt="Docker" src="https://img.shields.io/badge/Docker-21262D?style=flat-square&amp;logo=docker&amp;logoColor=D97757">
        <img alt="JWT" src="https://img.shields.io/badge/JWT-21262D?style=flat-square&amp;logo=jsonwebtokens&amp;logoColor=D97757">
      </p>
      <ul>
        <li>Idempotent payments and refunds, with a per-sender Redis lock</li>
        <li>Transactional outbox that publishes payment events to Kafka</li>
        <li>A separate database for the account and transaction services</li>
        <li>Email notifications driven by Kafka events</li>
        <li>Stateless JWT authentication</li>
      </ul>
      <p><b>Source:</b> <a href="https://github.com/darshanPC25/payment-processing-system">payment-processing-system</a><br>
      <b>Services:</b> <a href="https://github.com/darshanPC25/payment-processing-account-service">account</a>, <a href="https://github.com/darshanPC25/payment-processing-transaction-service">transaction</a>, <a href="https://github.com/darshanPC25/payment-processing-notification-service">notification</a>, <a href="https://github.com/darshanPC25/payment-processing-frontend">frontend</a><br>
      <b>Screenshots:</b> <a href="https://github.com/darshanPC25/payment-processing-system#screenshots">see the app</a></p>
    </td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td width="1000">
      <h3>Real-Time Public Transport ETA &amp; Smart Ticketing</h3>
      <p>A public transport system that tracks buses live, predicts arrival times and handles tickets.</p>
      <p>
        <img alt="Java" src="https://img.shields.io/badge/Java-21262D?style=flat-square&amp;logo=openjdk&amp;logoColor=D97757">
        <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-21262D?style=flat-square&amp;logo=springboot&amp;logoColor=D97757">
        <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-21262D?style=flat-square&amp;logo=postgresql&amp;logoColor=D97757">
        <img alt="PostGIS" src="https://img.shields.io/badge/PostGIS-21262D?style=flat-square">
        <img alt="Redis" src="https://img.shields.io/badge/Redis-21262D?style=flat-square&amp;logo=redis&amp;logoColor=D97757">
        <img alt="WebSocket" src="https://img.shields.io/badge/WebSocket-21262D?style=flat-square">
        <img alt="JWT" src="https://img.shields.io/badge/JWT-21262D?style=flat-square&amp;logo=jsonwebtokens&amp;logoColor=D97757">
        <img alt="Docker" src="https://img.shields.io/badge/Docker-21262D?style=flat-square&amp;logo=docker&amp;logoColor=D97757">
      </p>
      <ul>
        <li>Real-time bus tracking, with live updates over WebSocket</li>
        <li>ETA prediction</li>
        <li>Crowd density estimation</li>
        <li>Smart ticketing</li>
        <li>Role-based authentication</li>
      </ul>
      <p><b>Source:</b> no public repository yet</p>
    </td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td width="1000">
      <h3>Legal Document Management System</h3>
      <p>A system for managing legal documents digitally, with a traceable record of every change.</p>
      <p>
        <img alt="Java" src="https://img.shields.io/badge/Java-21262D?style=flat-square&amp;logo=openjdk&amp;logoColor=D97757">
        <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-21262D?style=flat-square&amp;logo=springboot&amp;logoColor=D97757">
        <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-21262D?style=flat-square&amp;logo=postgresql&amp;logoColor=D97757">
        <img alt="REST APIs" src="https://img.shields.io/badge/REST_APIs-21262D?style=flat-square">
      </p>
      <ul>
        <li>Document version control</li>
        <li>Audit trails</li>
        <li>Chain of custody</li>
        <li>Role-based access control</li>
      </ul>
      <p><b>Source:</b> no public repository yet</p>
    </td>
  </tr>
</table>

## `~/github-stats`

<p align="center">
  <img alt="GitHub statistics for darshanPC25" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=darshanPC25&amp;theme=github_dark&amp;bg_color=0D1117&amp;border_color=30363D&amp;title_color=D97757&amp;text_color=E6EDF3&amp;icon_color=8FAE7E&amp;chart_color=D97757">
  <img alt="Most-used languages by commits for darshanPC25" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=darshanPC25&amp;theme=github_dark&amp;bg_color=0D1117&amp;border_color=30363D&amp;title_color=D97757&amp;text_color=E6EDF3&amp;icon_color=8FAE7E&amp;chart_color=D97757">
</p>
<p align="center">
  <img alt="GitHub contribution streak for darshanPC25" src="https://streak-stats.demolab.com?user=darshanPC25&amp;background=0D1117&amp;border=30363D&amp;stroke=30363D&amp;ring=D97757&amp;fire=D97757&amp;currStreakNum=E6EDF3&amp;sideNums=E6EDF3&amp;currStreakLabel=D97757&amp;sideLabels=8FAE7E&amp;dates=8B949E&amp;disable_animations=true">
</p>

## `~/developer-activity`

<p align="center">
  <img alt="Contribution activity over the last year, with public repository count, for darshanPC25" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=darshanPC25&amp;theme=github_dark&amp;bg_color=0D1117&amp;border_color=30363D&amp;title_color=D97757&amp;text_color=E6EDF3&amp;icon_color=8FAE7E&amp;chart_color=D97757">
</p>

## `~/philosophy`

<picture>
  <source media="(max-width: 600px)" srcset="./assets/philosophy-mobile.svg">
  <img alt="Build things that solve real problems. Understand a system before scaling it. Write code the next person can maintain. Design for failure, then test for it." src="./assets/philosophy.svg" width="100%">
</picture>

## `~/connect`

<p>
  <a href="https://github.com/darshanPC25"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-21262D?style=flat-square&amp;logo=github&amp;logoColor=D97757"></a>
  <a href="https://www.linkedin.com/in/darshanpc"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-21262D?style=flat-square"></a>
  <a href="https://paridarshan-portfolio.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-21262D?style=flat-square&amp;logo=vercel&amp;logoColor=D97757"></a>
  <a href="https://leetcode.com/darshanpc25/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-21262D?style=flat-square&amp;logo=leetcode&amp;logoColor=D97757"></a>
  <a href="https://www.geeksforgeeks.org/user/darshanpc25/"><img alt="GeeksforGeeks" src="https://img.shields.io/badge/GeeksforGeeks-21262D?style=flat-square&amp;logo=geeksforgeeks&amp;logoColor=D97757"></a>
  <a href="mailto:goodparidarshan@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-21262D?style=flat-square&amp;logo=gmail&amp;logoColor=D97757"></a>
</p>

<picture>
  <source media="(max-width: 600px)" srcset="./assets/footer-mobile.svg">
  <img alt="Thanks for visiting my profile." src="./assets/footer.svg" width="100%">
</picture>
