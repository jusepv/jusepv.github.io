<h2 id="research-projects">Research Projects</h2>

<ul class="research-projects" role="list">
  {% for project in site.data.publications.main %}
  <li>
    <h3>
      {% if project.pdf %}
      <a href="{{ project.pdf }}">{{ project.title }}</a>
      {% else %}
      {{ project.title }}
      {% endif %}
    </h3>
    {% if project.authors %}
    <div>{{ project.authors }}</div>
    {% endif %}
    {% if project.conference %}
    <div><em>{{ project.conference }}</em></div>
    {% endif %}
    <div class="research-project-details">
      {% if project.image %}
      <img src="{{ project.image }}" alt="Overview of {{ project.title | escape }}" loading="lazy">
      {% endif %}
      <div>
        {% if project.notes %}
        <ul class="research-project-notes">
          {% for note in project.notes %}
          <li>{{ note }}</li>
          {% endfor %}
        </ul>
        {% endif %}
        {% comment %}
        {% if project.pdf %}
        <a href="{{ project.pdf }}" target="_blank" rel="noopener">PDF</a>
        {% endif %}
        {% endcomment %}
        {% if project.code or project.page or project.bibtex %}
        <div class="research-project-links">
          {% if project.code %}
          <a href="{{ project.code }}" target="_blank" rel="noopener">Code</a>
          {% endif %}
          {% if project.page %}
          <a href="{{ project.page }}" target="_blank" rel="noopener">Project Page</a>
          {% endif %}
          {% if project.bibtex %}
          <a href="{{ project.bibtex }}" target="_blank" rel="noopener">BibTeX</a>
          {% endif %}
        </div>
        {% endif %}
      </div>
    </div>
  </li>
  {% endfor %}
</ul>
