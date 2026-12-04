---
title: Home
---

{% assign profile = site.data.profile %}

<section class="hero">
  <div class="hero-avatar">
    <div class="avatar-ring">
      {% if profile.avatar and profile.avatar != "" %}
        <img src="{{ profile.avatar | relative_url }}" alt="{{ profile.name }}" fetchpriority="high" decoding="async">
      {% else %}
        <div class="avatar-fallback">{{ profile.name | slice: 0 }}</div>
      {% endif %}
    </div>
  </div>
  <div class="hero-copy">
    <p class="eyebrow">{{ profile.institution }}</p>
    <h1>{{ profile.name }}</h1>
    {% if profile.title and profile.title != "" %}
      {% assign roles = profile.title | split: " | " %}
      <div class="role-row">
        {% for role in roles %}
          <span class="role-chip">{{ role }}</span>
        {% endfor %}
      </div>
    {% endif %}
    {% if profile.location and profile.location != "" %}
      <p class="hero-location">
        {% include icon.html name="location" %}
        <span>{{ profile.location }}</span>
      </p>
    {% endif %}
    <p class="hero-tagline">{{ profile.tagline }}</p>
    {% if profile.links and profile.links.size > 0 %}
      <div class="button-row">
        {% for link in profile.links %}
          {% assign href = link.url %}
          {% assign icon_key = link.label | downcase %}
          {% if forloop.first %}
            {% assign btn_class = "button" %}
          {% else %}
            {% assign btn_class = "button ghost" %}
          {% endif %}
          {% if href contains '://' %}
            <a class="{{ btn_class }}" href="{{ href }}" target="_blank" rel="noopener noreferrer">
              {% include icon.html name=icon_key %}
              <span>{{ link.label }}</span>
            </a>
          {% elsif href contains 'mailto:' %}
            <a class="{{ btn_class }}" href="{{ href }}" data-email="{{ href | remove: 'mailto:' }}">
              {% include icon.html name=icon_key %}
              <span>{{ link.label }}</span>
            </a>
          {% else %}
            <a class="{{ btn_class }}" href="{{ href | relative_url }}">
              {% include icon.html name=icon_key %}
              <span>{{ link.label }}</span>
            </a>
          {% endif %}
        {% endfor %}
      </div>
    {% endif %}
  </div>
</section>

<section id="about" class="content-section reveal">
  <div class="section-heading">
    <p>About</p>
    <h2>Research profile</h2>
  </div>
  <div class="about-grid">
    <div class="card about-bio">
      <h3>Biography</h3>
      <p>{{ profile.bio }}</p>
    </div>
    <div class="about-side">
      <div class="card">
        <h3 class="card-title-icon">
          {% include icon.html name="school" %}
          <span>Affiliation</span>
        </h3>
        <p>{{ profile.affiliation }}</p>
        {% if profile.advisor and profile.advisor != "" %}
          <p class="muted">Advised by {{ profile.advisor }}</p>
        {% endif %}
      </div>
      <div class="card">
        <h3>Research interests</h3>
        <ul class="tag-list">
          {% for item in profile.interests %}
            <li>{{ item }}</li>
          {% endfor %}
        </ul>
      </div>
    </div>
  </div>
</section>

<section id="news" class="content-section reveal">
  <div class="section-heading">
    <p>Highlights</p>
    <h2>Recent news</h2>
  </div>
  <div class="card timeline-card">
    <ol class="timeline">
      {% for item in profile.news %}
        <li class="timeline-item reveal">
          <span class="timeline-date">{{ item.date }}</span>
          <p class="timeline-text">{{ item.text }}</p>
        </li>
      {% endfor %}
    </ol>
  </div>
</section>

<section id="publications" class="content-section reveal">
  <div class="section-heading">
    <p>Output</p>
    <h2>Selected publications <span class="heading-count">{{ site.data.publications.size }}</span></h2>
  </div>
  <div class="stack">
    {% for paper in site.data.publications %}
      {% assign paper_index = forloop.index %}
      <article class="publication-card">
        <div class="publication-layout{% unless paper.image and paper.image != '' %} no-image{% endunless %}">
          {% if paper.image and paper.image != "" %}
            <a class="publication-image-wrap" href="{{ paper.image | relative_url }}" target="_blank" rel="noopener noreferrer" title="Open full figure">
              <img class="publication-image" src="{{ paper.image | relative_url }}" alt="{{ paper.title }}" loading="lazy" decoding="async">
            </a>
          {% endif %}
          <div class="publication-copy">
            <div class="publication-topline">
              <strong class="publication-kicker">{{ paper.venue_short | default: paper.year }}</strong>
              <span class="publication-venue">{{ paper.venue }}</span>
            </div>
            <h3>{{ paper.title }}</h3>
            <p class="authors">{{ paper.authors }}</p>
            {% if paper.badges and paper.badges.size > 0 %}
              <div class="badge-row">
                {% for badge in paper.badges %}
                  <span class="badge badge-{{ badge.tone | default: 'neutral' }}">{{ badge.text }}</span>
                {% endfor %}
              </div>
            {% endif %}
            {% if paper.tldr %}
              <p class="publication-tldr">{{ paper.tldr }}</p>
            {% endif %}
            {% if paper.abstract or paper.links.size > 0 %}
              <div class="action-row">
                {% if paper.abstract %}
                  <button class="action-button abstract-btn" type="button" aria-expanded="false" aria-controls="abstract-{{ paper_index }}">
                    {% include icon.html name="chevron" %}
                    <span>Abstract</span>
                  </button>
                {% endif %}
                {% if paper.links %}
                  {% for link in paper.links %}
                    {% assign href = link.url %}
                    {% assign link_text = link.label | default: link.name %}
                    {% assign link_icon = link_text | downcase %}
                    {% if href == "#" %}
                      <span class="action-button is-disabled" title="Coming soon">
                        {% include icon.html name=link_icon %}
                        <span>{{ link_text }}</span>
                      </span>
                    {% elsif href contains '://' %}
                      <a class="action-button" href="{{ href }}" target="_blank" rel="noopener noreferrer">
                        {% include icon.html name=link_icon %}
                        <span>{{ link_text }}</span>
                      </a>
                    {% elsif href contains 'mailto:' %}
                      <a class="action-button" href="{{ href }}">
                        {% include icon.html name=link_icon %}
                        <span>{{ link_text }}</span>
                      </a>
                    {% else %}
                      <a class="action-button" href="{{ href | relative_url }}">
                        {% include icon.html name=link_icon %}
                        <span>{{ link_text }}</span>
                      </a>
                    {% endif %}
                  {% endfor %}
                {% endif %}
              </div>
            {% endif %}
          </div>
        </div>
        {% if paper.abstract %}
          <div class="abstract-panel" id="abstract-{{ paper_index }}">
            <div class="abstract-panel-inner">
              <div class="abstract-content">
                <p class="abstract-label">Abstract</p>
                {{ paper.abstract | markdownify }}
              </div>
            </div>
          </div>
        {% endif %}
      </article>
    {% endfor %}
  </div>
</section>

<section id="experience" class="content-section reveal">
  <div class="section-heading">
    <p>Background</p>
    <h2>Education and experience</h2>
  </div>
  <div class="section-grid">
    <div class="card">
      <h3>Education</h3>
      <div class="mini-timeline">
        {% for item in profile.education %}
          <article class="entry">
            <div class="entry-topline">
              <strong>{{ item.degree }}</strong>
              <span>{{ item.period }}</span>
            </div>
            <p class="entry-org">{{ item.institution }}</p>
            <p class="muted">{{ item.detail }}</p>
          </article>
        {% endfor %}
      </div>
    </div>
    <div class="card">
      <h3>Experience</h3>
      <div class="mini-timeline">
        {% for item in profile.experience %}
          <article class="entry">
            <div class="entry-topline">
              <strong>{{ item.role }}</strong>
              <span>{{ item.period }}</span>
            </div>
            <p class="entry-org">{{ item.organization }}</p>
            <p class="muted">{{ item.detail }}</p>
          </article>
        {% endfor %}
      </div>
    </div>
  </div>
</section>

{% if profile.honors and profile.honors.size > 0 %}
  <section class="content-section reveal">
    <div class="section-heading">
      <p>Recognition</p>
      <h2>Honors</h2>
    </div>
    <div class="card">
      <ul class="honor-list">
        {% for honor in profile.honors %}
          <li class="honor-item">
            <span class="honor-main">
              {% include icon.html name="trophy" %}
              <strong>{{ honor.title }}</strong>
            </span>
            <span class="honor-year">{{ honor.year }}</span>
          </li>
        {% endfor %}
      </ul>
    </div>
  </section>
{% endif %}

{% if profile.projects and profile.projects.size > 0 %}
  <section class="content-section reveal">
    <div class="section-heading">
      <p>Build</p>
      <h2>Projects</h2>
    </div>
    <div class="section-grid">
      {% for project in profile.projects %}
        <article class="card project-card">
          <h3>{{ project.name }}</h3>
          <p>{{ project.summary }}</p>
          {% assign href = project.url %}
          {% if href contains '://' %}
            <a class="project-link" href="{{ href }}" target="_blank" rel="noopener noreferrer">View project</a>
          {% elsif href contains 'mailto:' %}
            <a class="project-link" href="{{ href }}">View project</a>
          {% else %}
            <a class="project-link" href="{{ href | relative_url }}">View project</a>
          {% endif %}
        </article>
      {% endfor %}
    </div>
  </section>
{% endif %}

<section id="contact" class="content-section contact-card reveal">
  <div>
    <p class="eyebrow">Contact</p>
    <h2>Open to research collaboration and full-time opportunities in computer vision and robotics (Class of 2027).</h2>
    <button class="contact-email copy-email" type="button" data-email="{{ profile.email }}" title="Click to copy">{{ profile.email }}</button>
  </div>
  <div class="contact-links">
    <a class="button" href="mailto:{{ profile.email }}" data-email="{{ profile.email }}">
      {% include icon.html name="email" %}
      <span>Email me</span>
    </a>
    {% for link in profile.links %}
      {% unless link.label == "Email" %}
        {% assign href = link.url %}
        {% assign icon_key = link.label | downcase %}
        {% if href contains '://' %}
          <a class="button ghost" href="{{ href }}" target="_blank" rel="noopener noreferrer">
            {% include icon.html name=icon_key %}
            <span>{{ link.label }}</span>
          </a>
        {% elsif href contains 'mailto:' %}
          <a class="button ghost" href="{{ href }}" data-email="{{ href | remove: 'mailto:' }}">
            {% include icon.html name=icon_key %}
            <span>{{ link.label }}</span>
          </a>
        {% else %}
          <a class="button ghost" href="{{ href | relative_url }}">
            {% include icon.html name=icon_key %}
            <span>{{ link.label }}</span>
          </a>
        {% endif %}
      {% endunless %}
    {% endfor %}
  </div>
</section>
