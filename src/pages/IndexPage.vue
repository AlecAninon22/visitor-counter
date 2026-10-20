<template>
  <q-page class="index-page" padding>
    <!-- LOGO SLIDESHOW (top-left container) -->
    <div class="logo-container">
      <transition name="fade" mode="out-in">
        <q-img
          :key="currentLogo"
          :src="logos[currentLogo].src"
          :class="[
            'logo-img',
            {
              'tagum-small': logos[currentLogo].size === 'small',
              'tagum-medium': logos[currentLogo].size === 'medium',
              'tagum-medium-large': logos[currentLogo].size === 'medium-large'
            }
          ]"
        />
      </transition>
    </div>

    <!-- CLOCK (top right) -->
    <div class="theClock fade-in-once">{{ time }}</div>

    <!-- MAIN CONTENT -->
    <div class="content-wrapper">
      <q-container class="main-content">
        <!-- HOLIDAY TITLE -->
        <div class="col lighting text-center fade-title">
          <h2 class="holiday-line">UNDAS 2026</h2>
          <!-- <h2 class="holiday-line"> Holiday Tree</h2> -->
        </div>

        <!-- Daily Visitor Count -->
        <div class="col dailyVisitor text-center">
          <h2>DAILY VISITOR'S COUNT</h2>
        </div>

        <!-- Date -->
        <div class="col november22 text-center">
          <h2>{{ currentDate }}</h2>
        </div>

        <!-- Counter -->
        <div class="col text-center">
          <h1 class="total-in">{{ data.totalIn}}</h1>
          <div class="crowd-counter-fixed">
            Crowd Count: {{ data.counter }}
          </div>
        </div>

      </q-container>
    </div>
  </q-page>
</template>

<script setup>
import { reactive, ref, onMounted, onBeforeUnmount } from 'vue'

// Reactive data
const data = reactive({
  counter: 0, // Net visitors (IN - OUT)
  totalIn: 0, // Total visitors entered
  totalOut: 0
})

// Logo rotation logic
const logos = [
  { src: 'tagumLogo.png', size: 'small' },
  { src: '7oh.png', size: 'medium' },
  { src: 'cictmoLogo.png', size: 'small' }
]

const currentLogo = ref(0)
let logoTimer = null

onMounted(() => {
  logoTimer = setInterval(() => {
    currentLogo.value = (currentLogo.value + 1) % logos.length
  }, 4000)
})

onBeforeUnmount(() => {
  clearInterval(timer)
  clearInterval(logoTimer)
})

// Clock logic
const time = ref(getCurrentTime())
const currentDate = ref(getCurrentDate())
let timer = null

function getCurrentTime () {
  const now = new Date()
  let hours = now.getHours()
  const minutes = now.getMinutes().toString().padStart(2, '0')
  const seconds = now.getSeconds().toString().padStart(2, '0')
  const timeformat = hours >= 12 ? 'PM' : 'AM'
  hours = hours % 12 || 12
  return `${hours.toString().padStart(2, '0')}:${minutes}:${seconds} ${timeformat}`
}

function getCurrentDate () {
  const now = new Date()
  const options = { weekday: 'long', month: 'long', day: 'numeric', year: 'numeric' }
  return now.toLocaleDateString('en-US', options).toUpperCase()
}

// Fetch visitor count logic
const fetchVisitorCount = async () => {
  try {
    const response = await fetch('https://database.tagumcity.gov.ph/visitorcounter/Display.php', {
      method: 'GET',
      headers: {
        Accept: 'application/json'
      }
    })

    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`)

    const result = await response.json()
    console.log(result) // { TotalIN: "1", TotalOUT: "1" }

    // Convert to numbers
    const totalIn = parseInt(result.TotalIN || 0)
    const totalOut = parseInt(result.TotalOUT || 0)

    data.totalIn = totalIn
    data.totalOut = totalOut
    data.counter = Math.max(totalIn - totalOut, 17) // prevent negative values
  } catch (error) {
    console.error('Error fetching visitor count:', error)
  }
}

onMounted(() => {
  fetchVisitorCount()
  setInterval(fetchVisitorCount, 1000) // update every 30 seconds

  timer = setInterval(() => {
    time.value = getCurrentTime()
    currentDate.value = getCurrentDate()
  }, 1000)
})

onBeforeUnmount(() => clearInterval(timer))
</script>

<style scoped>
/* ===== FONT IMPORTS ===== */
@import url('https://fonts.googleapis.com/css2?family=Berkshire+Swash&family=Lexend+Tera:wght@400;700&family=Righteous&display=swap');
@import url('https://fonts.cdnfonts.com/css/seven-segment');
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700&display=swap');

/* ===== PAGE LAYOUT ===== */
.index-page {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  overflow: hidden;
  background: transparent;
}

/* ===== LOGO STYLING ===== */
.logo-container {
  position: fixed;
  top: 1rem;
  left: 1rem;
  z-index: 1500;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-img {
  width: clamp(45px, 7vw, 90px);
  height: auto;
  object-fit: contain;
  transition: transform 0.3s ease;
}

.logo-img:hover {
  transform: scale(1.05);
}

/* Logo Sizes */
.tagum-small { width: clamp(35px, 6vw, 75px); opacity: 0.95; transform: scale(0.95); }
.tagum-medium { width: clamp(60px, 8vw, 100px); }
.tagum-medium-large { width: clamp(70px, 9vw, 115px); transform: scale(1.03); }

/* --- Responsive Logo Adjustments --- */
@media (max-width: 768px) {
  .logo-container { top: 0.5rem; left: 0.5rem; }
  .logo-img { width: clamp(35px, 15vw, 60px); }
  .tagum-small { width: clamp(25px, 12vw, 55px); }
  .tagum-medium-large { width: clamp(55px, 20vw, 95px); }
}

@media (max-width: 480px) {
  .logo-img { width: clamp(30px, 18vw, 50px); }
  .tagum-small { width: clamp(22px, 15vw, 45px); }
  .tagum-medium-large { width: clamp(50px, 22vw, 85px); }
}

/* Fade Transition for Logo */
.fade-enter-active, .fade-leave-active { transition: opacity 1.2s ease-in-out; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

/* ===== CLOCK ===== */
.theClock {
  position: fixed;
  top: 1rem;
  right: 1.5rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-family: "Lexend Tera", sans-serif;
  color: white;
  font-size: clamp(0.9rem, 1.5vw, 1.3rem);
  letter-spacing: 0.5px;
  background: rgba(0, 0, 0, 0.35);
  padding: 0.4rem 0.8rem;
  border-radius: 10px;
  z-index: 2000;
  white-space: nowrap;
  backdrop-filter: blur(6px);
}

.fade-in-once { animation: fadeIn 1.2s ease-in-out both; }

@media (max-width: 767px) {
  .theClock {
    top: auto;
    right: 50%;
    bottom: 2.5rem;
    transform: translateX(50%);
    font-size: clamp(0.8rem, 2vw, 0.8rem);
    padding: 0.3rem 0.7rem;
    border-radius: 8px;
  }
}

@media (max-width: 768px) {
  .theClock {
    top: auto;
    right: 50%;
    bottom: 4rem;
    transform: translateX(50%);
    font-size: clamp(0.8rem, 2vw, 0.5rem);
    padding: 0.3rem 0.7rem;
    border-radius: 8px;
  }
}

/* Fix: Keep clock at top-right for small landscape screens (like 667x375) */
@media screen and (max-width: 768px) and (orientation: landscape) {
  .theClock {
    top: 1rem !important;
    right: 1.5rem !important;
    bottom: auto !important;
    transform: none !important;
  }
}

@media screen and (min-width: 770px) and (orientation: landscape) {
  .theClock {
    top: 1rem !important;
    right: 1.5rem !important;
    bottom: auto !important;
    transform: none !important;
    font-size: clamp(0.8rem, 2vw, 0.5rem);
  }
}

@media (min-width: 1240px) {
  .theClock {
    top: auto;
    right: 50%;
    bottom: 3rem;
    transform: translateX(50%);
    font-size: clamp(0.8rem, 2vw, 1rem);
    padding: 0.3rem 0.7rem;
    border-radius: 8px;
  }
}

/* ---- CLOCK: Portrait screens smaller than 400px ---- */
@media screen and (max-width: 400px) and (orientation: portrait) {
  .theClock {
    font-size: clamp(0.7rem, 3vw, 0.85rem);
    padding: 0.25rem 0.55rem;
  }
}

@media screen and (max-width: 550px) and (orientation: portrait) {
  .theClock {
    bottom: 3.5rem;
    font-size: clamp(0.7rem, 3vw, 0.85rem);
    padding: 0.25rem 0.55rem;
  }
}

/* ---- CLOCK: Landscape screens smaller than 715px ---- */
@media screen and (max-width: 715px) and (orientation: landscape) {
  .theClock {
    font-size: clamp(0.65rem, 2vw, 0.65rem);
    padding: 0.25rem 0.55rem;
  }
}

/* ===== HOLIDAY TITLE ===== */
.lighting {
  position: absolute;
  top: 5%;
  left: 50%;
  transform: translateX(-50%);
  text-align: center;
  z-index: 10;
  width: 100%;
}

.holiday-line {
  color: #fff;
  font-family: 'Cinzel', serif;
  font-weight: 600;
  font-size: clamp(1.8rem, 5vw, 5.5rem);
  margin: 0;
  letter-spacing: 4px;
  -webkit-text-stroke: 0.6px #000;
  paint-order: stroke fill;
  text-shadow:
    0 0 6px rgba(255, 255, 255, 0.8),
    0 0 16px rgba(255, 255, 255, 0.7),
    0 0 30px rgba(255, 215, 0, 0.6),
    0 0 45px rgba(255, 140, 0, 0.5);
  animation: pulseGlow 2s infinite alternate ease-in-out;
}

.holiday-line + .holiday-line { margin-top: 0.5em; }

@media (max-width: 768px) {
  .lighting { top: 6%; }
  .holiday-line { font-size: clamp(1.5rem, 6vw, 3rem); }
  .holiday-line + .holiday-line { margin-top: 0.4em; }
}

@media (max-width: 480px) {
  .lighting { top: 9%; }
  .holiday-line { font-size: clamp(1.2rem, 7vw, 2.3rem); }
  .holiday-line + .holiday-line { margin-top: 0.3em; }
}

@keyframes pulseGlow {
  0% {
    text-shadow:
      0 0 6px rgba(255, 255, 255, 0.6),
      0 0 14px rgba(255, 255, 255, 0.6),
      0 0 25px rgba(255, 215, 0, 0.4);
  }
  100% {
    text-shadow:
      0 0 10px rgba(255, 255, 255, 0.9),
      0 0 25px rgba(255, 255, 255, 0.8),
      0 0 45px rgba(255, 255, 255, 0.8);
      /* 0 0 45px rgba(255, 215, 0, 0.7); */
  }
}

/* ===== DAILY VISITOR / DATE ===== */
.dailyVisitor h2,
.november22 h2 {
  /* color: #fbbf24; */
  color: #fff;
  font-family: "Lexend Tera", sans-serif;
  font-size: clamp(1rem, 3vw, 2rem);
  margin: 0; /* removed previous 0.5rem margin */
  text-shadow:
    0 0 4px rgba(0, 0, 0, 0.9),
    0 0 8px rgba(0, 0, 0, 0.8),
    2px 2px 4px rgba(0, 0, 0, 0.9);
}

/* Positioning Below Title */
.dailyVisitor + .november22 {
  margin-top: 0; /* completely removes space between the two lines */
}

/* ===== VISITOR COUNTER ===== */
.total-in {
  color: white;
  font-family: "Righteous", sans-serif;
  font-weight: bold;
  text-align: center;
  margin: 1rem 0;
  font-size: clamp(4rem, 15vw, 11rem);
  line-height: 1;
}

.count {
  color: #ffffffcc;
  font-family: "Lexend Tera", sans-serif;
  font-size: clamp(0.9rem, 2vw, 1.3rem);
  margin-top: 0.3rem;
  text-shadow: 0 0 6px rgba(255, 255, 255, 0.6);
}

/* ===== FIXED CROWD COUNTER (CENTER BOTTOM) ===== */
.crowd-counter-fixed {
  position: fixed;
  left: 50%;
  bottom: 1rem;
  transform: translateX(-50%);
  font-family: "Lexend Tera", sans-serif;
  font-size: clamp(0.8rem, 1.5vw, 1.2rem);
  color: white;
  background: rgba(0, 0, 0, 0.35);
  padding: 0.5rem 1rem;
  border-radius: 10px;
  backdrop-filter: blur(6px);
  z-index: 3000;
  white-space: nowrap;
}

/* Small Phones (≤480px) */
@media (max-width: 480px) {
  .crowd-counter-fixed {
    bottom: 0.5rem;
    font-size: clamp(0.65rem, 3vw, 0.9rem);
    padding: 0.35rem 0.7rem;
  }
}

/* Landscape small devices (short height <450px) */
@media (max-height: 450px) and (orientation: landscape) {
  .crowd-counter-fixed {
    bottom: 0.4rem;
    font-size: clamp(0.55rem, 2vw, 0.85rem);
  }
}

/* Medium Devices (481px – 768px) */
@media (min-width: 481px) and (max-width: 768px) {
  .crowd-counter-fixed {
    bottom: 0.8rem;
    font-size: clamp(0.75rem, 2.5vw, 1rem);
    padding: 0.45rem 0.9rem;
  }
}

/* Lrge Devices (481px – 768px) */
@media (min-width: 769px) and (max-width: 950px) {
  .crowd-counter-fixed {
    bottom: 0.8rem;
    font-size: clamp(0.75rem, 2.5vw, 1.3rem);
    padding: 0.45rem 0.9rem;
  }
}

@media (max-height: 900px) and (orientation: landscape) {
  .crowd-counter-fixed {
    bottom: 0.4rem;
    font-size: clamp(0.55rem, 2vw, 0.6rem);
    transform: translateX(-50%); /* keep centered */
  }
}

/* ===== RESPONSIVE SPACING ===== */
@media (min-width: 1025px) and (max-width: 1300px){
  .dailyVisitor { margin-top: 12rem; }
  .november22 { margin-top: 1rem; }
  .total-in { margin-top: 2rem; }
}

@media (min-width: 1024px) and (max-width: 1024px) and (orientation:landscape){
  .holiday-line { margin-top: 10%;}
  .dailyVisitor,
  .november22 {
    margin-top: -10vh;
  }
  .total-in { font-size: clamp(4rem, 10.5vw, 10rem); }
}

@media (min-width: 1280px) and (max-width: 1285px), (max-height: 853px) and (orientation:landscape) {
  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.8rem, 2.5vw, 1.2rem);
  }
  .dailyVisitor + .november22 {
    margin-top: 0; /* ensure no gap */
  }
  .holiday-line {
    margin-top: 9vh;
  }
}

@media (min-width: 1286px) and (max-width: 1365px), (min-height: 515) and (max-height: 515)  and (orientation:landscape) {
  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.8rem, 2.5vw, 1.2rem);
  }

  .november22{
    margin-bottom: -10vh;
  }

  .holiday-line {
    margin-top: 2vh;
  }
}

@media (min-width: 1366px) and (max-width: 1366px) {
  .holiday-line { margin-top: 6%; font-size: clamp(1.8rem, 7vw, 9rem);}
  .total-in { font-size: clamp(4rem, 11vw, 10rem); }
  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.75rem,3vw, 1.6rem);
  }
}

@media (min-width: 1367px) and (max-width: 1500px) {
  .holiday-line { margin-top: 1vh; font-size: clamp(1.5rem, 4vw, 5rem);}
  .total-in { font-size: clamp(4rem, 11vw, 10rem); }
  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.75rem,3vw, 1.6rem);
  }
}

@media (min-width: 1180px) and (max-width: 1180px) {
  .holiday-line { margin-top: 5%;}
  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.75rem, 2.5vw, 1.3rem);
  }
  .count {font-size: clamp(0.75rem, 2.5vw, 1.1rem);}
  .total-in { font-size: clamp(4rem, 10vw, 11rem); }
}

@media (max-width: 1023px) and (min-width: 769px) {
  .dailyVisitor { margin-top: 11rem; }
  .november22 { margin-top: 0.8rem; }
  .total-in { margin-top: 1.8rem; }
}

@media (min-width: 768px) and (max-width: 768px){
  .holiday-line { margin-top: 15%;}
}

@media (min-width: 790px) and (max-width: 820px) {
  .holiday-line { margin-top: 15%; font-size: clamp(1.8rem, 8vw, 5.5rem);}
  .dailyVisitor, .november22 {
    margin-top: -10vh;
  }
}

@media (max-width: 767px) {
  .dailyVisitor { margin-top: 9rem; }
  .november22 { margin-top: 0.6rem; }
}

@media (min-width: 740px) and (max-width: 767px),  (orientation: landscape) {
  .dailyVisitor { margin-top: 9rem; }
  .november22 { margin-top: 0.6rem; }
}

@media (min-width: 416px) and (max-width: 429px) {
  .dailyVisitor { margin-top: 1rem; }
  .november22 { margin-top: 0.5rem; }
  .total-in { margin-top: 1.2rem; }
}

@media (min-width: 430px) and (max-width: 450px) {
  .dailyVisitor { margin-top: 1rem; }
  .november22 { margin-top: 0.5rem; }
  .total-in { margin-top: 1.2rem; }
  .holiday-line { margin-top: 15%;}
}

@media (min-width: 451px) and (max-width: 480px) {
  .dailyVisitor { margin-top: 1rem; }
  .november22 { margin-top: 0.5rem; }
  .total-in { margin-top: 1.2rem; }
}

@media (min-width: 400px) and (max-width: 415px){
  .holiday-line { margin-top: 15%;}
  .dailyVisitor { margin-top: 1rem; }
  .november22 { margin-top: 0.5rem; }
  .total-in { margin-top: 1.2rem; font-size: clamp(4.5rem, 2.5vw, 1.2rem);}
  .count {font-size: clamp(0.75rem, 2.5vw, 1.2rem);}
}

@media (min-width: 300px) and (max-width: 390px){
  .holiday-line { margin-top: 15%;}
  .dailyVisitor { margin-top: 5rem; }
  .november22 { margin-top: 0.5rem; }
  .total-in { margin-top: 1.2rem; }
  .count {font-size: clamp(0.75rem, 2.5vw, 1.2rem);}
}

@media screen and (min-width: 540px) and (max-width: 555px)
  and (min-height: 255px) and (max-height: 295px)
  and (orientation: landscape) {

  .holiday-line {
    font-size: clamp(0.7rem, 0.5vw, 0.6rem);
    margin-top: 5%;
  }

  .dailyVisitor {
    font-size: clamp(0.2rem, 0.3vw, 0.6rem);
    margin-top: 5rem;
  }

  .november22 {
    margin-top: 0.5rem;
  }

  .total-in {
    margin-top: 1.2rem;
  }

  .count {
    font-size: clamp(0.75rem, 2.5vw, 1.2rem);
  }
}

/* ===== SHORT SCREENS (e.g., signage) ===== */
@media (max-height: 500px) {
  .holiday-line { margin-bottom: 0.8rem; }
  .dailyVisitor h2 { font-size: clamp(0.9rem, 2.5vw, 1.6rem); }
  .november22 h2 { font-size: clamp(0.8rem, 2vw, 1.4rem); }
  .total-in { font-size: clamp(3rem, 10vw, 8rem); margin-top: 0.5rem; }
  .count { font-size: clamp(0.8rem, 1.5vw, 1.1rem); }
}

@media (max-height: 400px) {
  .total-in { font-size: clamp(2.5rem, 9vw, 6rem); }
  .count { font-size: clamp(0.7rem, 1.3vw, 1rem); }
}

/* ===== SMALL SCREENS (PORTRAIT + LANDSCAPE) ===== */
@media (max-width: 1024px), (max-height: 600px) and (orientation:landscape) {
  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.8rem, 2.5vw, 1.2rem);
  }
  .dailyVisitor + .november22 {
    margin-top: 0; /* ensure no gap */
  }
}

@media (min-width: 1024px) and (max-width: 1024px), (max-height: 1366px) and (orientation:portrait) {
  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.8rem, 2.5vw, 1.2rem);
  }
  .dailyVisitor + .november22 {
    margin-top: 0; /* ensure no gap */
  }
  .holiday-line {
    margin-top: 9vh;
    font-size: clamp(1.8rem, 7vw, 9rem);
  }
}

/* ===== TABLETS & MEDIUM PHONES (INCLUDING LANDSCAPE) ===== */
@media (max-width: 768px), (orientation: landscape) and (max-height: 500px) {
  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.75rem, 2.8vw, 1.1rem);
  }
  .dailyVisitor + .november22 {
    margin-top: 0;
  }
  .count { margin-top: 1vh;}
  .total-in { margin-top: 2vh;}
}

/* ===== EXTRA SMALL PHONES (PORTRAIT OR LANDSCAPE) ===== */
@media (max-width: 480px), (min-height: 400px) and (max-height: 550px) {
  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.7rem, 3vw, 1rem);
    margin-top: -2vh;
  }
  .dailyVisitor + .november22 {
    margin-top: 0;
  }
  .total-in { margin-top: 3vh;}
}

/* ===== HOLIDAY TITLE ADJUSTMENTS FOR SMALL / LANDSCAPE SCREENS ===== */
@media (max-width: 768px) and (orientation: landscape) {
  .holiday-line {
    font-size: clamp(1rem, 5vw, 2.5rem);
  }
}

@media (max-width: 740px) and (max-width: 745px) and (orientation: landscape) {
  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.7rem, 3vw, 1rem);
    margin-top: 5vh;
  }
}

@media (max-width: 480px) and (orientation: landscape) {
  .holiday-line {
    font-size: clamp(0.9rem, 6vw, 2rem);
  }
}

/* ===== Small Landscape Screens (iPhone 6/7/8, SE, etc.) ===== */
@media screen and (min-width: 640px) and (max-width: 740px)
  and (min-height: 360px) and (max-height: 420px)
  and (orientation: landscape) {

  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.6rem, 1.8vw, 0.9rem) !important;
    margin-top: -15vh;
  }

  .november22 h2 {
    margin-top: -8vh !important;
  }

  .total-in { margin-top: -2vh;}

  .holiday-line {
    font-size: clamp(0.9rem, 4.5vw, 2rem) !important;
    margin-top: -2vh;
  }
}

/* ===== Small Landscape Screens (iPhone 6/7/8, SE, etc.) ===== */
@media screen and (min-width: 720px) and (max-width: 720px)
  and (min-height: 540px) and (max-height: 540px)
  and (orientation: landscape) {

  .dailyVisitor h2,
  .november22 h2 {
    font-size: clamp(0.6rem, 1.8vw, 0.9rem) !important;
    margin-top: -10vh;
  }

  .november22 h2 {
    margin-top: -2vh !important;
  }

  .total-in { margin-top: -2vh;}

  .holiday-line {
    font-size: clamp(1rem, 5.5vw, 2.9rem) !important;
    margin-top: 2vh;
  }
}

@media screen and (min-width: 840px) and (max-width: 845px)
  and (min-height: 330px) and (max-height: 390px)
  and (orientation: landscape) {

  .dailyVisitor h2 {
    font-size: clamp(0.6rem, 1.3vw, 0.9rem) !important;
    margin-top: -1vh !important;
  }
  .november22 h2 {
    font-size: clamp(0.6rem, 1.3vw, 0.9rem) !important;
  }

  .november22 h2 {
    margin-top: -8vh !important;
  }

  .holiday-line {
    font-size: clamp(0.9rem, 4vw, 1.8rem) !important;
    margin-top: 5vh;
  }

  .total-in{
    margin-top: -3vh;
  }
}

@media screen and (min-width: 896px) and (max-width: 898px)
  and (min-height: 414px) and (max-height: 415px)
  and (orientation: landscape) {

  .dailyVisitor h2 {
    font-size: clamp(0.6rem, 1.3vw, 0.9rem) !important;
    margin-top: -1vh !important;
  }
  .november22 h2 {
    font-size: clamp(0.6rem, 1.3vw, 0.9rem) !important;
  }

  .november22 h2 {
    margin-top: -8vh !important;
  }

  .holiday-line {
    font-size: clamp(0.9rem, 4vw, 1.8rem) !important;
    margin-top: 5vh;
  }

  .total-in{
    margin-top: -3vh;
  }
}

@media screen and (min-width: 913px) and (max-width: 935px)
  and (min-height: 400px) and (max-height: 430px)
  and (orientation: landscape) {

  .dailyVisitor h2 {
    font-size: clamp(0.6rem, 1.3vw, 0.9rem) !important;
    margin-top: 2vh !important;
  }
  .november22 h2 {
    font-size: clamp(0.6rem, 1.3vw, 0.9rem) !important;
  }

  .november22 h2 {
    margin-top: -5vh !important;
  }

  .holiday-line {
    font-size: clamp(0.9rem, 4vw, 2rem) !important;
    margin-top: 5vh;
  }

  .total-in{
    margin-top: -3vh;
  }

  .count {font-size: clamp(0.6rem, 2vw, 0.7rem);}
}

@media screen and (min-width: 900px) and (max-width: 912px)
  and (min-height: 1368px) and (max-height: 1368px)
  and (orientation: portrait) {

  .dailyVisitor h2 {
    font-size: clamp(0.6rem, 5vw, 1.5rem) !important;
    margin-top: -10vh !important;
  }
  .november22 h2 {
    font-size: clamp(0.6rem, 5vw, 1.5rem) !important;
    margin-top: 1.5vh !important;
  }

  .holiday-line {
    font-size: clamp(1rem, 8vw, 5rem) !important;
    margin-top: 15vh;
  }

  .total-in{
    margin-top: 3vh;
  }

  .count {font-size: clamp(0.6rem, 2vw, 0.7rem);}
}

@media screen and (min-width: 1368px) and (max-width: 1368px)
  and (min-height: 912px) and (max-height: 912px)
  and (orientation: landscape) {

  .dailyVisitor h2 {
    font-size: clamp(0.6rem, 5vw, 1.5rem) !important;
    margin-top: 0 !important;
  }
  .november22 h2 {
    font-size: clamp(0.6rem, 5vw, 1.5rem) !important;
    margin-top: 1.5vh !important;
  }

  .holiday-line {
    font-size: clamp(1rem, 8vw, 6rem) !important;
    margin-top: 10vh;
  }

  .total-in{
    margin-top: 3vh;
  }

  .count {font-size: clamp(0.6rem, 2vw, 0.7rem);}
}

/* ===== Small Landscape Screens (iPhone 6/7/8, SE, etc.) ===== */
@media screen and (min-width: 882px) and (max-width: 885px)
  and (min-height: 330px) and (max-height: 345px)
  and (orientation: landscape) {

  .dailyVisitor h2 {
    font-size: clamp(0.6rem, 1.3vw, 0.9rem) !important;
    margin-top: -8vh !important;
  }
  .november22 h2 {
    font-size: clamp(0.6rem, 1.3vw, 0.9rem) !important;
  }

  .november22 h2 {
    margin-top: -9.5vh !important;
  }

  .holiday-line {
    font-size: clamp(0.9rem, 4vw, 1.8rem) !important;
    margin-top: 2vh;
  }

  .total-in{
    margin-top: -5vh;
  }
}

@media screen and (min-width: 853px) and (max-width: 855px){
  .holiday-line{
    font-size: clamp(1.9rem, 8vw, 6rem);
    margin-top: 15%;
  }
  .dailyVisitor {
    margin-top: -15%;
  }
}

@media screen and (min-width: 890px) and (max-width: 900px)
  and (min-height: 400px) and (max-height: 414px)
  and (orientation: landscape) {

  .dailyVisitor h2 {
    font-size: clamp(0.6rem, 1.3vw, 0.9rem) !important;
    margin-top: -8vh !important;
  }
  .november22 h2 {
    font-size: clamp(0.6rem, 1.3vw, 0.9rem) !important;
    margin-top: -5vh !important;
  }

  .holiday-line {
    font-size: clamp(0.9rem, 4vw, 1.8rem) !important;
  }

  .total-in{
    margin-top: -3vh;
  }
}

</style>
