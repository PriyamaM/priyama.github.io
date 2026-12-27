---
layout: academic
published: false
permalink: /legacy-home/
title: Home
redirect_from:
  - /about/
  - /about.html
---

<div class="intro" markdown="1">
<figure class="profile">
  <span class="profile-photo">
    <img src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="{{ site.author.name }}" width="1093" height="1456">
  </span>
  <figcaption>
    <a class="profile-email" href="mailto:{{ site.author.email }}" title="Email {{ site.author.email }}">
      <span class="email-address">{{ site.author.email }}</span>
      <span class="email-label">Email</span>
    </a>
    <a href="{{ site.cv_url | escape_once }}" target="_blank" rel="noopener noreferrer">CV (PDF)</a>
  </figcaption>
</figure>

<script>
  // Keep measuring the address even when a large font requires the shorter label.
  if ('ResizeObserver' in window) {
    const email = document.querySelector('.profile-email');
    const address = email.querySelector('.email-address');
    const observer = new ResizeObserver(() => {
      email.classList.toggle('compact', address.offsetWidth > email.clientWidth);
    });
    observer.observe(email);
    observer.observe(address);
  }
</script>

# {{ site.author.bio }}

I am a Postdoctoral Fellow at Princeton University. I am visiting the University of Oxford during the 2026–27 academic year. I received my PhD in Economics from the University of Warwick.

I am an applied microeconomist. My research spans (i) political economy, where I study how institutions shape policy choices; (ii) development and culture, where I study how norms and informal institutions shape behavior; and (iii) gender, where I study inequality within households and labor markets. I use experimental and observational methods, drawing on administrative data, text-as-data, and machine-learning tools. My current projects focus on India, Denmark, and the United Kingdom.

</div>

{% include research.html %}


<h2 id="contact">Contact</h2>
<p><a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a></p>
<p>I am especially glad to hear from researchers based in low- and middle-income countries.</p>
