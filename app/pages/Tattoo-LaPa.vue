<script setup>
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { SplitText } from "gsap/SplitText";

gsap.registerPlugin(SplitText, ScrollTrigger);

const aboutUsText = ref('');
const viewHeight = watch()

onMounted(()=>{
  console.log(useViewport())
  document.fonts.ready.then(function () {
    textAnimation()
    tattooImgsAnim()
  });

  const textAnimation = ()=>{
    let split = SplitText.create(aboutUsText.value, { 
      type: "words, chars, lines",
      //mask: "lines",
    });

    gsap.set(split.chars, {
      opacity: 0,
      filter: "blur(4px)"
    })

    gsap.to(split.chars, {
      opacity: 1,
      y: 0,
      filter: "blur(0)",
      stagger: 0.01,
      ease: "power4.inOut",
      scrollTrigger: {
        trigger: aboutUsText.value,
        start: "center 50%",
        end: "bottom 10%",
        scrub: true,
        pin: aboutUsText.value,
        toggleActions: "play none none reverse",
      }
    })
  }

  const tattooImgsAnim = ()=>{
    ScrollTrigger.create({
      trigger: '.tattoo-imgs',
      start: "top 10%",
      endTrigger: ".img3",
      end: "top 10%",
      pin: true,
      pinSpacing: true,
      anticipatePin: 1
    })
    gsap.from(".img1", {
    y: 700,
    scale: 0.8,
    scrollTrigger: {
      trigger: ".img1",
      containerAnimation: null,
      start: "top 80%",
      end: "top 10%",
      scrub: true,
    }
  });

  gsap.from(".img2", {
    scale: 0.8,
    ease: "power2.out",
    scrollTrigger: {
      trigger: ".img2",
      start: "top 80%",
      end: "top 10%",
      scrub: true,
    }
  });

  gsap.from(".img3", {
    y: 1000,
    scale: 0.8,
    scrollTrigger: {
      trigger: ".img3",
      start: "top 80%",
      end: "top 10%",
      scrub: true,
    }
  });
  }
})
</script>

<template>
  <nav class="flex justify-between w-1/2 sticky top-0 ml-auto p-5 pl-0 z-10">
    <ul class="flex gap-4 menu-links" >
      <li>
        Artists
        <span class="link-underline"></span>
      </li>
      <li>
        Tattoos
        <span class="link-underline"></span>
      </li>
      <li>
        Studio
        <span class="link-underline"></span>
      </li>
    </ul>
    <button class="main-cta">Termin Buchen</button>
  </nav>

  
  <div class="h-screen w-screen absolute top-0 left-0 p-5 overflow-hidden flex flex-col justify-between">
    <h1 class="w-1/2">
      <div>Tattoo Studio</div>
      <div class="uppercase">True Canvas</div>
    </h1>
    <div class="hero-content w-full flex justify-between items-end">
      <div class="img-hero-text pb-8">
          <img src="/assets/img/tattoo/Tattoo Machine PNG 1.png" alt="" class="w-14 gun-img">
          <p class="underheader">Neues Projekt? Mit uns kommst du zu deinem Traum Tattoo</p>
          <div class="flex gap-3 pt-8">
            <p>4,5</p>
            <div class="flex gap-1 text-sm stars"><img src="/assets/img/tattoo/star.svg" alt=""><img src="/assets/img/tattoo/star.svg" alt=""><img src="/assets/img/tattoo/star.svg" alt=""><img src="/assets/img/tattoo/star.svg" alt=""><img src="/assets/img/tattoo/star.svg" alt=""></div>
          </div>
          <p class="small-text">Based on 312 Reviews</p>
      </div>
      <div class="hero-imgs flex mr-14">
        <div><img src="/assets/img/tattoo/SmilingMan.png" alt=""></img></div>
        <div><img src="/assets/img/tattoo/StudioFoto.png" alt=""></div>
      </div>
    </div>
    <div class="flex w-full justify-between">
      <p class="small-text">Geöffnet Mon—Fr 13-17 Uhr</p>
      <a href="" class="small-text underline">Wilheminenstraße 74—1160 Wien</a>
    </div>
  </div>
    

  <main class="">
    <section class="pt-32">
      <p class="text-center section-2-text" ref="aboutUsText">Wir bieten ein unvergleichlich breites Spektrum an Stilen, vom Realismus über Dotwork bis zu abstrakten Motiven, und Tattoos, die durch Leidenschaft und weltweite Expertise geprägt sind.</p>
      <div class="w-full">
        <div class="w-1/2 ml-auto">
          <p class="max-w-xs pt-14">True Canvas ist weit mehr als ein Studio – es ist ein Raum, in dem Kunst und Gemeinschaft verschmelzen.</p>
        </div>
      </div>
    </section>
    <section class="img-section">
      <div class="tattoo-imgs flex">
        <div class="img1"><img src="/assets/img/tattoo/tattoo1.jpeg" alt=""></div>
        <div class="img2"><img src="/assets/img/tattoo/tattoo2.jpeg" alt=""></div>
        <div class="img3"><img src="/assets/img/tattoo/tattoo3.jpeg" alt=""></div>
      </div>
    </section>
    <section style="height: 1000px"></section>
  </main>
</template>

<style scoped>
* {
  font-family: 'Helvetica';
}
h1 > div {
  font-size: 6rem;
  letter-spacing: -0.5rem;
  line-height: 84%;
}
div, li, p {
  font-size: 22px;
  line-height: 28px;
  letter-spacing: -0.05rem;
}
.small-text{
  font-size: 0.9rem;
}

/*Nav*/
.main-cta{
  background-color: #D0312D;
  color: white;
  padding: 2px 8px;
  border-radius: 4px;
}
.main-cta:hover{
  opacity: 0.9;
}
.menu-links li{
  cursor: pointer;
  position: relative;
  display: inline-block;
}
/* Die eigentliche Linie */
.link-underline::after {
  content: "";
  position: absolute;
  right: 0;
  width: 0;
  bottom: -2px;
  background: #000;
  height: 2px;
  transition-property: width;
  transition-duration: 0.3s;
  transition-timing-function: ease-out;
}

/* HOVER → fährt von links nach rechts rein */
.menu-links li:hover .link-underline::after {
  left: 0;
  right: auto;
  width: 100%;
}

/*hero*/
.underheader{
  text-indent: 60px;
  max-width: 276px;
  text-transform: uppercase;
}
.img-hero-text{
  padding-left: 7vw;
}
.gun-img{
  transform: rotate(150deg);
  margin-left: -2rem;
}
.stars{
  width: 16px;
}
.hero-imgs{
  margin-top: -5rem;
}
.hero-imgs img{
  width: calc(1vh*38);
}
.hero-imgs div:first-child {
  transform: rotate(359deg);
}
.hero-imgs div:last-child {
  transform: rotate(10deg);
  padding-top: 90px;
}

main{
  margin-top: 100vh;
}
/*Section 1*/
.section-2-text{
  font-size: 3.4rem;
  letter-spacing: -0.2rem;
  line-height: normal;
  max-width: 1050px;
  margin: 0 auto;
}

/*section imgs*/
.img-section{
  margin-top: 50vh;
}
.tattoo-imgs {
  margin: 0 auto;
  width: fit-content;
  gap: 8vw;
}
.tattoo-imgs .img1{
  width: 18vw;
}
.tattoo-imgs .img2{
  width: 32vw;
}
.tattoo-imgs .img3{
  width: 20vw;
}
</style>