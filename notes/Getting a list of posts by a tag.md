---
up:
  - "[[Jekyll]]"
down:
left:
right:
external sources:
---
```html
<h1>{{page.title}}</h1>
{% for tag in site.tags %}
  <h2>{{tag.first}}</h2>
  {% for post in site.posts %}
    <ul>
    {% if post.tags contains {{tag.first}} %} <--------- The line you are interested in
      <li><a href={{post.url}}>{{post.title}}</a></li>
    {% endif %}
    </ul>
  {% endfor %}
{% endfor %}
```