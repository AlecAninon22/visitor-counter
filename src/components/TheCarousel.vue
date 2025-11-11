<template>
  <div>

    <q-carousel
      v-model="slide"
      swipeable
      animated
      padding
      class="theCaro text-purple rounded-borders"
    >
      <q-carousel-slide name="style" class="no-wrap flex-center">
        <div> <q-img src= "tagumLogo.png" alt="logo1" class="logo1"/> </div>
      </q-carousel-slide>
      <q-carousel-slide name="tv" class="no-wrap flex-center">
        <div> <q-img src= "7oh.png" alt="logo2" class="logo2"/> </div>
      </q-carousel-slide>
      <q-carousel-slide name="layers" class="no-wrap flex-center">
        <div> <q-img src= "PBCICTMO.png" alt="logo3" class="logo3"/> </div>
      </q-carousel-slide>
    </q-carousel>
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted } from 'vue'

export default {
  setup () {
    const slide = ref('style')
    const slides = ['style', 'tv', 'layers']
    let interval = null

    onMounted(() => {
      interval = setInterval(() => {
        // Get the current index and calculate the next one
        const currentIndex = slides.indexOf(slide.value)
        slide.value = slides[(currentIndex + 1) % slides.length]
      }, 2000)
    })

    onUnmounted(() => {
      clearInterval(interval)
    })

    return {
      slide
    }
  }
}
</script>

<style>
.theCaro{
  color:aquamarine;
  top: 1vh;
  background:transparent;
}

.logo1 {
  width: 12vw;
  object-fit: contain;
}

.logo2 {
  width: 12vw;
  max-width: 143px;
}

.logo3 {
  width: 14vw;
  max-width: 200px;
}
</style>
