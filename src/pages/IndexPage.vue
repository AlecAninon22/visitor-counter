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
        <!-- UNDAS TITLE -->
        <div class="lighting text-center">
          <h2>Lighting of</h2>
          <h2>the Holiday Tree</h2>
        </div>

        <!-- Daily Visitor Count -->
        <div class="col dailyVisitor text-center">
          <h2>DAILY VISITOR'S COUNT</h2>
        </div>

        <!-- Date -->
        <div class="col date text-center">
          <h2>{{ currentDate }}</h2>
        </div>

        <!-- Counter -->
        <div class="col text-center">
          <h1 class="total-in">{{ data.totalIn }}</h1>
          <!-- <p class="count">Total Visitor: {{ data.counter }}</p> -->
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
  { src: 'PBCICTMO.png', size: 'medium-large' }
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
    data.counter = Math.max(totalIn - totalOut, 0) // prevent negative values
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

<style>
@import url('https://fonts.cdnfonts.com/css/seven-segment');
@import url('https://fonts.googleapis.com/css2?family=Lexend+Tera:wght@400;700&family=Great+Vibes&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Righteous&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Berkshire+Swash&family=Great+Vibes&family=Mooli&family=The+Nautigal:wght@400;700&display=swap');

/* --- PAGE LAYOUT --- */
.index-page {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  overflow: hidden;
  background: transparent;
}

/* LOGO CONTAINER (top-left) */
.logo-container {
  position: fixed;
  top: 1rem;
  left: 1rem;
  z-index: 1500;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* LOGO IMAGE (responsive scaling) */
.logo-img {
  width: clamp(45px, 7vw, 90px); /* auto scales by viewport width */
  height: auto;
  object-fit: contain;
  transition: transform 0.3s ease;
}

.logo-img:hover {
  transform: scale(1.05);
}

/* --- MOBILE ADJUSTMENTS --- */
@media (max-width: 768px) {
  .logo-container {
    top: 0.5rem;
    left: 0.5rem;
  }

  .logo-img {
    width: clamp(35px, 15vw, 60px); /* smaller on mobile */
  }
}

@media (max-width: 480px) {
  .logo-img {
    width: clamp(30px, 18vw, 50px); /* extra small for phones */
  }
}

/* FADE TRANSITION FOR LOGOS */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 1.2s ease-in-out;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Tagum Logo — smaller and better scaled */
.tagum-small {
  width: clamp(35px, 5vw, 70px);
  height: auto;
  opacity: 0.95; /* optional for softer look */
  transform: scale(0.95); /* subtle shrink */
}

/* Responsive adjustment for mobile */
@media (max-width: 768px) {
  .tagum-small {
    width: clamp(25px, 12vw, 55px);
  }
}

@media (max-width: 480px) {
  .tagum-small {
    width: clamp(22px, 15vw, 45px);
  }
}

/* Small logo (Tagum) */
.tagum-small {
  width: clamp(45px, 6vw, 75px);
}

/* Medium logo (7OH) */
.tagum-medium {
  width: clamp(60px, 8vw, 100px);
}

/* Medium-Large logo (PBCICTMO) — slightly larger than medium */
.tagum-medium-large {
  width: clamp(70px, 9vw, 115px);
  height: auto;
  transform: scale(1.03);
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .tagum-medium-large {
    width: clamp(55px, 20vw, 95px);
  }
}

@media (max-width: 480px) {
  .tagum-medium-large {
    width: clamp(50px, 22vw, 85px);
  }
}
/* ////////////////////////////////// */
/* Add vertical spacing when screen height is small */
@media (max-height: 500px) {
  .lighting h2 {
    margin-bottom: 0.8rem; /* space below UNDAS 2025 */
  }

  .dailyVisitor {
    margin-top: 2.8rem; /* push Daily Visitor text downward */
  }

  .dailyVisitor h2 {
    font-size: clamp(0.9rem, 2.5vw, 1.6rem); /* make text fit smaller screens */
  }

  .date h2 {
    font-size: clamp(0.8rem, 2vw, 1.4rem);
  }
}

/* CLOCK (top-right, fade in once) */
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
  background-color: rgba(0, 0, 0, 0.35);
  padding: 0.4rem 0.8rem;
  border-radius: 10px;
  box-sizing: border-box;
  z-index: 2000;
  white-space: nowrap;
  backdrop-filter: blur(6px);
}

/* This class triggers fade only once */
.fade-in-once {
  animation: fadeIn 1.2s ease-in-out both;
}

/* --- CLOCK ON MOBILE --- */
@media (max-width: 768px) {
  .theClock {
    top: auto;
    right: 50%;
    bottom: 1rem;
    transform: translateX(50%);
    font-size: clamp(0.8rem, 3vw, 1rem);
    padding: 0.3rem 0.7rem;
    border-radius: 8px;
  }
}

/* --- TITLES --- */
.lighting {
  position: absolute;
  top: 5%; /* lower a bit to avoid top overlap */
  left: 50%;
  transform: translateX(-50%);
  width: 100%;
  text-align: center;
  z-index: 5;
  padding-bottom: 2rem;
}

.lighting h2 {
  font-family: "Great Vibes", cursive;
  font-size: clamp(2rem, 6vw, 7rem);
  color: #fff;
  font-weight: 600;
  margin: 0;
  line-height: 1.25; /* fix squeezed text */
  letter-spacing: 5px;
}

/* Subtle glowing animation */
/* @keyframes pulseGlow {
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
      0 0 45px rgba(255, 215, 0, 0.7);
  }
} */

/* Move UNDAS 2025 lower on smaller screens */
@media (max-width: 768px) {
  .lighting {
    top: 6%; /* lower it slightly for tablets and small laptops */
  }
}

@media (max-width: 480px) {
  .lighting {
    top: 9%; /* lower it more for phones */
  }

  .lighting h2 {
    font-size: clamp(1.2rem, 6vw, 2.5rem); /* slightly smaller text for narrow screens */
    letter-spacing: 1.5px;
  }
}

/* --- SUBTITLES --- */
.date h2,
.dailyVisitor h2 {
  color: white;
  font-family: "Lexend Tera", sans-serif;
  font-size: clamp(1rem, 3vw, 2rem);
  margin: 0.5rem 0;

  /* Glowy effect with black outline */
  text-shadow:
    0 0 8px rgba(255, 255, 255, 0.9),
    0 0 16px rgba(255, 255, 255, 0.7),
    -1px -1.5px 0 #000,
    1px -1.5px 0 #000,
    -1px 1.5px 0 #000,
    1px 1.5px 0 #000;
}

/* --- COUNTER --- */
.total-in {
  color: white;
  font-family: "Righteous", sans-serif;
  font-weight: bold;
  text-align: center;
  margin: 1rem 0;
  font-size: clamp(4rem, 15vw, 20rem);
  line-height: 1;
}

.count {
  color: #ffffffcc;
  font-family: "Lexend Tera", sans-serif;
  font-size: clamp(0.9rem, 2vw, 1.3rem);
  margin-top: 0.3rem;
  text-shadow: 0 0 6px rgba(255, 255, 255, 0.6);
}

/* --- Responsive count for ultra-wide but short screens --- */
@media (max-height: 500px) and (min-width: 700px) {
  .total-in {
    font-size: clamp(3rem, 10vw, 8rem); /* slightly smaller to fit height */
    margin-top: 0.5rem;
  }

  .count {
    font-size: clamp(0.8rem, 1.5vw, 1.1rem);
  }

  .lighting h2 {
    font-size: clamp(1.2rem, 3vw, 2.5rem);
  }

  .dailyVisitor h2,
  .date h2 {
    font-size: clamp(0.8rem, 2vw, 1.4rem);
    margin-top: 4.5rem;
  }
}

/* --- Extra safety for extremely short screens (e.g. digital signage) --- */
@media (max-height: 400px) {
  .total-in {
    font-size: clamp(2.5rem, 9vw, 6rem);
  }
  .count {
    font-size: clamp(0.7rem, 1.3vw, 1rem);
  }
}

/* ================================
   FIX: Prevent overlap on resize
   ================================ */

/* Wrap both to group spacing */
.dailyVisitor,
.date {
  position: relative;
  display: block;
  margin-top: 1.2rem;
}

/* Larger screens */
@media (min-width: 1025px) {
  .dailyVisitor { margin-top: 6rem; }
  .date { margin-top: 1.2rem; }
}

/* Tablets / Medium screens */
@media (max-width: 1024px) {
  .dailyVisitor { margin-top: 6.5rem; }
  .date { margin-top: 0.8rem; }
}

/* Phones */
@media (max-width: 768px) {
  .dailyVisitor { margin-top: 7rem; }
  .date { margin-top: 0.6rem; }
}

/* Very small phones or rotated screens */
@media (max-width: 480px) {
  .dailyVisitor { margin-top: 8rem; }
  .date { margin-top: 0.3rem; }
}

/* Short screens / landscape */
@media (max-height: 600px) {
  .dailyVisitor { margin-top: 9rem; }
  .date { margin-top: 0.5rem; }
}

/* Very short display (LED TVs, kiosk screens) */
@media (max-height: 450px) {
  .dailyVisitor { margin-top: 10rem; }
  .date { margin-top: 0.4rem; }
}

</style>
