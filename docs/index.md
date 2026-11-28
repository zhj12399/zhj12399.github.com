# Home

I am currently working towards the Ph.D. degree at [Technische Universität München (TUM)](https://www.tum.de/).
My Supervisor is [Prof. Dr.-Ing. habil. Björn W. Schuller](http://schuller.one).
Prior to this, I received the B.S. and M.Eng. degrees from Beijing Institute of Technology, China, in 2023 and 2026, respectively.

# Affiliations

[Chair of Health Informatics (CHI)](https://kiinformatik.mri.tum.de/en/chair-health-informatics),
[Technische Universität München (TUM)](https://www.tum.de/),
Munich, Germany


# News

<ul class="news-list">
{% for post in site.posts limit:5 %}
  <li>
    {% if post.thumbnail %}<a class="news-thumb" href="{{ post.url | relative_url }}"><img src="{{ post.thumbnail | relative_url }}" alt=""></a>{% endif %}
    <div class="news-text">
      <span class="news-date">{% if post.display_date %}{{ post.display_date }}{% else %}{{ post.date | date: "%b %-d, %Y" }}{% endif %}</span>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <span class="news-excerpt">{{ post.excerpt | strip_html | strip }}</span>
    </div>
  </li>
{% endfor %}
</ul>

<p><a href="{{ '/news' | relative_url }}">All news &rarr;</a></p>

# Education
## Doctoral Education
* Degree: Doctor of Engineering (Dr.-Ing.)
* Time: August 2026 to present
* University: [Technische Universität München (TUM)](https://www.tum.de/)
* Affiliation: [Chair of Health Informatics (CHI)](https://kiinformatik.mri.tum.de/en/chair-health-informatics)
* Place: Munich, Germany

## Master Education
* Degree: Master of Engineering, Computer Technology
* Time: September 2023 to June 2026
* University: Beijing Institute of Technology
* Place: Beijing, China
* Supervisor: [Prof. Dr.-Ing. Kun Qian](https://eecsqian.com)

## Bachelor Education
* Degree: Bachelor of Engineering, Computer Science and Technology
* Time: September 2019 to June 2023
* University: Beijing Institute of Technology
* Place: Beijing, China

# Contact
haojie.zhang@tum.de

[Chair of Health Informatics (CHI)](https://kiinformatik.mri.tum.de/en/chair-health-informatics),
Neherstraße 1,
81675 München,
Germany