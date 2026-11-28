# News

{% for post in site.posts %}
<article class="news-post">
  <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
  <p class="news-meta">{% if post.display_date %}{{ post.display_date }}{% else %}{{ post.date | date: "%B %-d, %Y" }}{% endif %}</p>
  {{ post.content }}
</article>
{% unless forloop.last %}<hr>{% endunless %}
{% endfor %}
