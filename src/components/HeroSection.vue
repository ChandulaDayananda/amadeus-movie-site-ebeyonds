<template>
  <section class="hero">
    <video
        src="@/assets/HeaderVideo.mp4"
        autoplay
        muted
        loop
        playsinline
        class="hero-video"
    ></video>
  </section>
</template>

<style scoped lang="scss">
.hero {
  width: 100vw;
  height: 90vh;
  overflow: hidden;

  .hero-video {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 0;
  }
}

@media (max-width: 1024px) and (min-width: 768px) {
  .hero {
    height: 60vh; /* Set tablet height to 60vh */
    margin-left: calc(-50vw + 50%);
  }
}

@media (max-width: 767px) {
  .hero {
    height: 70vh;
    margin-left: calc(-50vw + 50%);
  }
}
</style>
