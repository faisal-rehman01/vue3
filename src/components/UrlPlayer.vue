<template>
  <div class="player">

    <h2>my vue js project</h2>
    <h2>🌐 URL Music Plyer</h2>


      <h2>paste Music URL </h2>
    <input
      v-model="songUrl"
      type="text"
      placeholder="Paste song URL here..."
    />

    <button @click="loadSong">Load Song</button>

 
    <audio ref="audio"></audio>


    <div class="controls">
      <button @click="playSong">▶️</button>
      <button @click="pauseSong">⏸</button>
    </div>

  
    <input
      type="range"
      min="0"
      :max="duration"
      v-model="currentTime"
      @input="seekSong"
    />

    <p>{{ formatTime(currentTime) }} / {{ formatTime(duration) }}</p>

  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const audio = ref(null)
const songUrl = ref('')


const currentTime = ref(0)
const duration = ref(0)

const loadSong = () => {
  if (!songUrl.value) return

  audio.value.src = songUrl.value
  audio.value.load()
}


const playSong = () => {
  audio.value.play()
}


const pauseSong = () => {
  audio.value.pause()
}


const seekSong = () => {
  audio.value.currentTime = currentTime.value
}

const formatTime = (time) => {
  let min = Math.floor(time / 60)
  let sec = Math.floor(time % 60)
  return `${min}:${sec < 10 ? '0' + sec : sec}`
}


onMounted(() => {
  audio.value.addEventListener('timeupdate', () => {
    currentTime.value = audio.value.currentTime
  })

  audio.value.addEventListener('loadedmetadata', () => {
    duration.value = audio.value.duration
  })
})
</script>

<style scoped>
.player {
  max-width: 400px;
  margin: auto;
  text-align: center;
}

input {
  width: 100%;
  margin: 10px 0;
  padding: 8px;
}

.controls button {
  margin: 5px;
  padding: 10px;
}
</style>