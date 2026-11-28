# News

{% assign years = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in years %}
## {{ year.name }}

<ul class="news-list">
{% for post in year.items %}
{% include news_item.html post=post %}
{% endfor %}
</ul>
{% endfor %}
