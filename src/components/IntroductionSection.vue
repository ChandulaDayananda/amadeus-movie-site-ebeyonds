<template>
  <section class="intro">
    <h1>MOVIE LIBRARY</h1>
    <p>
      Lorem ipsum dolor sit amet, consetetur sadipscing elitr,<br />
      sed diam nonumy eirmod tempor invidunt ut labore et<br />
      dolore magna aliquyam erat, sed diam voluptua.
    </p>
  </section>
</template>

<style scoped lang="scss">
@import "@/styles/variables"; // Ensure breakpoints etc. are available

.intro {
  padding: 60px 0 38px 5vw;   // More padding to left for left alignment
  text-align: left;           // LEFT aligned, not center

  h1 {
    font-size: 2.8rem;        // Larger title
    letter-spacing: 2px;
    font-weight: 700;
    margin-bottom: 22px;
    color: #fff;              // White, as in the screenshot
  }

  p {
    color: #bdbdbd;           // Lightened gray as in the image
    font-size: 1.21rem;
    line-height: 1.6;
    max-width: 600px;
    margin: 0;
    font-weight: 400;
    text-align: left;
  }
  background: #000; // Ensure the background matches the black in the screenshot
}

@media (max-width: 1024px) {
  .intro {
    padding: 48px 0 28px 4vw;
    h1 { font-size: 2rem; }
    p { font-size: 1.07rem; }
  }
}

@media (max-width: 767px) {
  .intro {
    padding: 32px 0 20px 5vw;
    h1 { font-size: 1.3rem; }
    p { font-size: 0.97rem; }
  }
}
</style>
