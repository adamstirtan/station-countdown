<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const STORAGE_KEY = 'station-countdown-v1'
const TRANSITION_MS = 5000

function makeStation(name, seconds) {
  return { id: crypto.randomUUID(), name, seconds }
}

const defaultStations = () => [
  makeStation('Station 1', 300),
  makeStation('Station 2', 300),
  makeStation('Station 3', 300),
  makeStation('Station 4', 300)
]

const stations = ref(defaultStations())
const currentIndex = ref(0)
const remainingMs = ref(stations.value[0].seconds * 1000)
const running = ref(false)
const showSetup = ref(false)
const hideControls = ref(false)
const soundOn = ref(true)
const autoAdvance = ref(true)
const loopRotation = ref(false)
const flashing = ref(false)
const transitionMessage = ref('')
const finishedAll = ref(false)

let timerId = null
let endAt = 0
let transitionTimer = null
let audioContext = null

const currentStation = computed(() => stations.value[currentIndex.value] || stations.value[0])
const nextStation = computed(() => {
  if (currentIndex.value + 1 < stations.value.length) return stations.value[currentIndex.value + 1]
  return loopRotation.value ? stations.value[0] : null
})
const totalMs = computed(() => (currentStation.value?.seconds || 0) * 1000)
const progress = computed(() => {
  if (!totalMs.value) return 0
  return Math.max(0, Math.min(1, remainingMs.value / totalMs.value))
})
const statusClass = computed(() => {
  if (finishedAll.value) return 'done'
  if (remainingMs.value <= 10000 && running.value) return 'danger'
  if (remainingMs.value <= 30000 && running.value) return 'warning'
  return ''
})
const formattedTime = computed(() => {
  const totalSeconds = Math.ceil(remainingMs.value / 1000)
  const hours = Math.floor(totalSeconds / 3600)
  const minutes = Math.floor((totalSeconds % 3600) / 60)
  const seconds = totalSeconds % 60
  if (hours > 0) return `${hours}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
  return `${minutes}:${String(seconds).padStart(2, '0')}`
})

function saveSettings() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify({
    stations: stations.value,
    currentIndex: currentIndex.value,
    soundOn: soundOn.value,
    autoAdvance: autoAdvance.value,
    loopRotation: loopRotation.value
  }))
}

function loadSettings() {
  try {
    const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || 'null')
    if (!saved?.stations?.length) return
    stations.value = saved.stations.map((station) => ({
      id: station.id || crypto.randomUUID(),
      name: station.name || 'Station',
      seconds: Math.max(1, Number(station.seconds) || 300)
    }))
    currentIndex.value = Math.min(Math.max(0, saved.currentIndex || 0), stations.value.length - 1)
    soundOn.value = saved.soundOn !== false
    autoAdvance.value = saved.autoAdvance !== false
    loopRotation.value = Boolean(saved.loopRotation)
    remainingMs.value = totalMs.value
  } catch {
    // Ignore broken saved settings and keep defaults.
  }
}

function ensureAudio() {
  if (!soundOn.value) return
  if (!audioContext) audioContext = new AudioContext()
  if (audioContext.state === 'suspended') audioContext.resume()
}

function beep(times = 3) {
  if (!soundOn.value) return
  ensureAudio()
  if (!audioContext) return
  const start = audioContext.currentTime
  for (let i = 0; i < times; i += 1) {
    const oscillator = audioContext.createOscillator()
    const gain = audioContext.createGain()
    oscillator.type = 'sine'
    oscillator.frequency.value = i === times - 1 ? 1046 : 880
    gain.gain.setValueAtTime(0.0001, start + i * 0.28)
    gain.gain.exponentialRampToValueAtTime(0.35, start + i * 0.28 + 0.02)
    gain.gain.exponentialRampToValueAtTime(0.0001, start + i * 0.28 + 0.22)
    oscillator.connect(gain).connect(audioContext.destination)
    oscillator.start(start + i * 0.28)
    oscillator.stop(start + i * 0.28 + 0.24)
  }
}

function tick() {
  remainingMs.value = Math.max(0, endAt - Date.now())
  if (remainingMs.value <= 0) finishStation()
}

function startTimer() {
  if (finishedAll.value) resetRotation()
  if (remainingMs.value <= 0) remainingMs.value = totalMs.value
  ensureAudio()
  running.value = true
  endAt = Date.now() + remainingMs.value
  clearInterval(timerId)
  timerId = setInterval(tick, 100)
}

function pauseTimer() {
  running.value = false
  clearInterval(timerId)
  remainingMs.value = Math.max(0, endAt - Date.now())
}

function toggleTimer() {
  running.value ? pauseTimer() : startTimer()
}

function resetStation() {
  pauseTimer()
  clearTimeout(transitionTimer)
  transitionMessage.value = ''
  finishedAll.value = false
  remainingMs.value = totalMs.value
}

function resetRotation() {
  currentIndex.value = 0
  resetStation()
}

function goToStation(index, autostart = false) {
  currentIndex.value = Math.max(0, Math.min(index, stations.value.length - 1))
  resetStation()
  if (autostart) startTimer()
}

function finishStation() {
  pauseTimer()
  remainingMs.value = 0
  flashing.value = true
  beep(4)
  setTimeout(() => { flashing.value = false }, 3200)

  const hasNext = currentIndex.value + 1 < stations.value.length || loopRotation.value
  if (autoAdvance.value && hasNext) {
    const nextIndex = currentIndex.value + 1 < stations.value.length ? currentIndex.value + 1 : 0
    transitionMessage.value = `Time to move: ${stations.value[nextIndex].name}`
    transitionTimer = setTimeout(() => {
      transitionMessage.value = ''
      goToStation(nextIndex, true)
    }, TRANSITION_MS)
  } else if (!hasNext) {
    finishedAll.value = true
    transitionMessage.value = 'All stations complete'
  } else {
    transitionMessage.value = 'Time is up'
  }
}

function nextStationNow() {
  clearTimeout(transitionTimer)
  transitionMessage.value = ''
  if (currentIndex.value + 1 < stations.value.length) goToStation(currentIndex.value + 1, running.value)
  else if (loopRotation.value) goToStation(0, running.value)
}

function previousStation() {
  clearTimeout(transitionTimer)
  transitionMessage.value = ''
  goToStation(currentIndex.value - 1, running.value)
}

function adjustTime(seconds) {
  remainingMs.value = Math.max(0, remainingMs.value + seconds * 1000)
  if (running.value) endAt = Date.now() + remainingMs.value
}

function setCurrentDuration(seconds) {
  currentStation.value.seconds = seconds
  if (!running.value) remainingMs.value = seconds * 1000
  saveSettings()
}

function addStation() {
  stations.value.push(makeStation(`Station ${stations.value.length + 1}`, 300))
  saveSettings()
}

function removeStation(index) {
  if (stations.value.length <= 1) return
  stations.value.splice(index, 1)
  if (currentIndex.value >= stations.value.length) currentIndex.value = stations.value.length - 1
  resetStation()
  saveSettings()
}

function moveStation(index, direction) {
  const target = index + direction
  if (target < 0 || target >= stations.value.length) return
  const [station] = stations.value.splice(index, 1)
  stations.value.splice(target, 0, station)
  saveSettings()
}

function updateStationSeconds(station, minutes, seconds) {
  station.seconds = Math.max(1, (Number(minutes) || 0) * 60 + (Number(seconds) || 0))
  if (station === currentStation.value && !running.value) remainingMs.value = station.seconds * 1000
  saveSettings()
}

function toggleFullscreen() {
  if (document.fullscreenElement) document.exitFullscreen()
  else document.documentElement.requestFullscreen()
}

function onKeydown(event) {
  if (event.target.matches('input, textarea, select')) return
  if (event.code === 'Space') { event.preventDefault(); toggleTimer() }
  if (event.key.toLowerCase() === 'r') resetStation()
  if (event.key.toLowerCase() === 'n') nextStationNow()
  if (event.key.toLowerCase() === 'p') previousStation()
  if (event.key.toLowerCase() === 'f') toggleFullscreen()
  if (event.key.toLowerCase() === 's') showSetup.value = !showSetup.value
  if (event.key.toLowerCase() === 'h') hideControls.value = !hideControls.value
}

watch([stations, currentIndex, soundOn, autoAdvance, loopRotation], saveSettings, { deep: true })

onMounted(() => {
  loadSettings()
  window.addEventListener('keydown', onKeydown)
})

onBeforeUnmount(() => {
  clearInterval(timerId)
  clearTimeout(transitionTimer)
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <main class="stage" :class="[statusClass, { flashing }]">
    <header class="topbar" v-show="!hideControls">
      <div>
        <p class="eyebrow">Station countdown</p>
        <h1>{{ currentStation.name }}</h1>
      </div>
      <div class="top-actions">
        <button @click="showSetup = !showSetup">Setup</button>
        <button @click="toggleFullscreen">Full screen</button>
        <button @click="hideControls = true">Hide controls</button>
      </div>
    </header>

    <section class="display" @click="hideControls && (hideControls = false)">
      <p class="station-count">Station {{ currentIndex + 1 }} of {{ stations.length }}</p>
      <div class="timer">{{ formattedTime }}</div>
      <p class="next" v-if="nextStation">Next: {{ nextStation.name }}</p>
      <p class="next" v-else>Final station</p>
      <div class="progress" aria-hidden="true"><span :style="{ width: `${progress * 100}%` }"></span></div>
    </section>

    <div class="transition" v-if="transitionMessage">{{ transitionMessage }}</div>

    <footer class="controls" v-show="!hideControls">
      <button class="primary" @click="toggleTimer">{{ running ? 'Pause' : 'Start' }}</button>
      <button @click="resetStation">Reset</button>
      <button @click="previousStation">Previous</button>
      <button @click="nextStationNow">Next</button>
      <button @click="adjustTime(-60)">-1 min</button>
      <button @click="adjustTime(60)">+1 min</button>
      <label><input type="checkbox" v-model="soundOn" /> Sound</label>
      <label><input type="checkbox" v-model="autoAdvance" /> Auto next</label>
      <label><input type="checkbox" v-model="loopRotation" /> Loop</label>
    </footer>

    <aside class="setup" v-if="showSetup && !hideControls">
      <div class="setup-head">
        <h2>Stations</h2>
        <button @click="showSetup = false">Close</button>
      </div>

      <div class="presets">
        <span>Current station:</span>
        <button v-for="minutes in [1, 3, 5, 10, 15]" :key="minutes" @click="setCurrentDuration(minutes * 60)">{{ minutes }} min</button>
        <button @click="beep(2)">Test sound</button>
      </div>

      <div class="station-row" v-for="(station, index) in stations" :key="station.id" :class="{ active: index === currentIndex }">
        <input class="name" v-model="station.name" @input="saveSettings" />
        <label>
          <input type="number" min="0" :value="Math.floor(station.seconds / 60)" @change="updateStationSeconds(station, $event.target.value, station.seconds % 60)" />
          min
        </label>
        <label>
          <input type="number" min="0" max="59" :value="station.seconds % 60" @change="updateStationSeconds(station, Math.floor(station.seconds / 60), $event.target.value)" />
          sec
        </label>
        <button @click="goToStation(index)">Show</button>
        <button @click="moveStation(index, -1)">Up</button>
        <button @click="moveStation(index, 1)">Down</button>
        <button @click="removeStation(index)">Remove</button>
      </div>

      <button class="add" @click="addStation">Add station</button>
      <p class="keys">Keys: Space start or pause, R reset, N next, P previous, F full screen, S setup, H hide controls.</p>
    </aside>
  </main>
</template>
