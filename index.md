---
layout: default
---
<div class="home-grid">
    <div class="about-column">
        <h1>I'm Yao<span class="emph">.</span></h1>
        <p class="tagline">aerospace engineer · composite manufacturing · process simulation</p>
        <p>Hello! Thanks for stopping by. I'm a Ph.D. student in the School of Aeronautics and Astronautics at Purdue University, working with Professor Dianyun Zhang. My research is on composite manufacturing: simulating how parts heat and cure in an autoclave, and building a digital twin for Automated Fiber Placement (AFP).</p>
        <p>I also manage the AFP Lab at the Indiana Manufacturing Institute and teach the Mechanics of Materials lab. I earned my B.S. and M.S. in Aerospace Engineering from Purdue, and an M.S. in Motorsport Engineering from IUPUI.</p>
        <p>Take a look at my <a href="/projects">projects</a>, or visit the <a href="/shop">shop</a> for my 3D prints.</p>
        <div class="contact-section">
            <p>See more of me below.</p>
            {% include 'social.html' markdown=0 | safe %}
        </div>
    </div>
    <div class="cards-column">
        <div class="base-card">
            <span class="card-badge"><i class="fa-solid fa-bolt-lightning"></i> RESEARCH</span>
            <p>Autoclave process modeling, conjugate heat transfer, cure kinetics, and AFP digital twins.</p>
        </div>
        <div class="base-card">
            <span class="card-badge"><i class="fa-solid fa-cube"></i> SHOP</span>
            <p>3D print files and printed parts that I design myself.</p>
        </div>
    </div>
</div>
