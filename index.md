---
title: Home
layout: default
---
Hello and thanks for stopping by! I'm a software engineer - I made this website to showcase my personal passion projects and talk about anything else that I find interesting. If you'd like to see more, feel free to check out my project write-ups or my blog!

<div class='showcase-container'>
  <hr/>
  <h2><a href='/projects.html'>Projects</a></h2>
  <a href='/projects.html'><img id='random-project-image'/></a>
</div>

<div class='showcase-container'>
  <hr/>
  <h2><a href='/blog.html'>Blog</a></h2>
  <a href='/blog.html'><img id='random-blog-image'/></a>
</div>


<script>
  async function setRandomShowcaseImage(imagesJsonFile, idName) {
    const response = await fetch(imagesJsonFile);
    const images = await response.json();
    const random = images[Math.floor(Math.random() * images.length)];
    document.getElementById(idName).src = random;
  }

  setRandomShowcaseImage('/project-image-showcase-list.json', 'random-project-image');
  setRandomShowcaseImage('/blog-image-showcase-list.json', 'random-blog-image');
</script>
