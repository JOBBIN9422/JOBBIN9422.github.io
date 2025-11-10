---
title: Home
layout: default
---

Thanks for visiting! I'm a software engineer - this website showcases some of my personal projects and anything else I that I find interesting. 

<div class='showcase-container'>
  <hr/>
  <h2><a href='/projects.html'>Projects</a></h2>
  <p>Personal programming projects I'm working on or have worked on in the past.</p>
  <a href='/projects.html'><img id='random-project-image'/></a>
</div>

<div class='showcase-container'>
  <hr/>
  <h2><a href='/blog.html'>Blog</a></h2>
  <p>Anything I find interesting!</p>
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
