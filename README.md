# llostinthesauce.github.io

The source for my personal site, [llostinthesauce.github.io](https://llostinthesauce.github.io/).

**Status:** under construction. For now it's a single placeholder page.

It's plain HTML and CSS with no build step or JavaScript. GitHub Pages serves the `main` branch as it is.

```text
index.html    the page
404.html      shown for missing addresses
images/       background and photo
robots.txt    asks all crawlers, search engines included, to stay away
```

To preview it, run this in the repo folder and open `http://localhost:8000`:

```bash
python3 -m http.server --bind 127.0.0.1 8000
```
