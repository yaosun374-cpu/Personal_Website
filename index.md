---
layout: default
---
<div class="home-grid">
    <div class="about-column">
        <h1>I'm Rohan<span class="emph">.</span></h1>
        <p class="tagline">aviation enthusiast · aerospace engineer · composite manufacturing</p>
        <p>Hello! Thanks for stopping by. I'm a junior at Purdue University studying Aerospace Engineering. Currently, I am working at the Composite Manufacturing and Simulation Center as an Underraduate Researcher under Professor Dianyun Zhang. In my time at the CMSC, I've become very familiar with composite manufacturing. However, I'm most interested in the intersection between aerodynamics and structures. For that reason, I'm looking to explore how aerodynamic effects interact with new lightweight high-strength composites. </p>
        <p>I love birds and planes, and spend hours trying to take pictures of them! Feel free to <a href="/photography">check those out.</a> Feedback—if you have any—is greatly appreciated, as I'm always trying to improve! My other hobbies include reading, hiking, badminton, and playing video games. Finally, here are some of my <a href="/favorites">favorites</a> if you'd like to learn more about me!</p>
        <div class="contact-section">
            <p>See more of me below.</p>
            {% include 'social.html' markdown=0 | safe %}
        </div>
    </div>
    <div class="cards-column">
        <!-- The headshot sits cleanly at the top of the right column -->
        <img src="../assets/headshot.jpg" alt="Rohan Kelkar" class="home-headshot">
        <div class="base-card">
            <span class="card-badge"><i class="fa-solid fa-bolt-lightning"></i> CURRENTLY</span>
            <p>Researching at the CMSC, focusing on experimentally confirming an FEA model for three-point bending of a composite panel with AFP defects.</p>
        </div>
        <div class="base-card">
            <span class="card-badge"><i class="fa-solid fa-plane"></i> RECENTLY</span>
            <p>Vehicle Lead for Purdue High Speed Plane. Doing trade studies to select a design for a Mach-speed aircraft that we are building from scratch.</p>
        </div>
    </div>
</div>