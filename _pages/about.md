---
layout: about
title: About
permalink: /
social: true
subtitle: <a href='https://ai.postech.ac.kr/'>Graduate School of Artificial Intelligence</a>, <a href='https://www.postech.ac.kr/'>POSTECH</a>, <a href='https://gengen.ai/'>GenGenAI</a>

profile:
  align: right
  image: Profile.jpg
  image_circular: false
  more_info: 

news: true
selected_papers: true
announcements:
  enabled: true
  scrollable: true
  limit: 5
---

I am a Research Scientist and Technical Lead at GenGenAI, working on generative AI, computer vision, and multimodal learning.

I received my Ph.D. from POSTECH. My research spans cross-modal retrieval, vision-language models, and synthetic data generation for real-world AI applications.


<style>
.news {
  margin-bottom: 20px !important;
}
.about-intro {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 155px;
  grid-template-areas: "bio photo";
  align-items: center;
  gap: clamp(32px, 5vw, 72px);
  max-width: 700px;
  margin-bottom: 28px;
}

.about-intro-photo-left {
  grid-template-columns: 155px minmax(0, 1fr);
  grid-template-areas: "photo bio";
}

.about-intro-no-photo {
  grid-template-columns: minmax(0, 1fr);
  grid-template-areas: "bio";
}

.about-intro-text {
  grid-area: bio;
  min-width: 0;
  font-size: 1.0625rem;
  line-height: 1.65;
}

.about-intro-text p:last-of-type {
  margin-bottom: 0;
}

.about-intro .profile {
  grid-area: photo;
  width: 100% !important;
  max-width: 155px;
  margin: 0 !important;
  float: none !important;
}

.about-intro .profile figure {
  margin: 0;
}

.about-intro .profile img {
  display: block;
  width: 100% !important;
  height: auto !important;
}

@media (min-width: 576px) {
  .about-intro .profile {
    transform: translateY(-6px);
  }
}

@media (max-width: 575px) {
  .about-intro,
  .about-intro-photo-left {
    grid-template-columns: minmax(0, 1fr);
    grid-template-areas: "photo" "bio";
    gap: 18px;
    max-width: 100%;
  }

  .about-intro-no-photo {
    grid-template-areas: "bio";
  }

  .about-intro .profile {
    justify-self: center;
  }
}
</style>
