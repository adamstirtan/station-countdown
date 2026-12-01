<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const STORAGE_KEY = 'big-countdown-v1'

const durationSeconds = ref(300)
const remainingMs = ref(durationSeconds.value * 1000)
const running = ref(false)
const showSetup = ref(false)
const hideControls = ref(false)
const soundOn = ref(true)
const loopOn = ref(false)
const loopDelaySeconds = ref(5)
const restartInSeconds = ref(0)
const flashing = ref(false)
const finished = ref(false)

let timerId = null
let loopTimerId = null
let loopTickId = null
let endAt = 0
let audioContext = null

const totalMs = computed(() => durationSeconds.value * 1000)
const progress = computed(() => Math.max(0, Math.min(1, remainingMs.value / totalMs.value)))
const statusClass = computed(() => {
  if (finished.value) return 'done'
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
    durationSeconds: durationSeconds.value,
    soundOn: soundOn.value,
    loopOn: loopOn.value,
    loopDelaySeconds: loopDelaySeconds.value
  }))
}

function loadSettings() {
  try {
    const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || 'null')
    if (!saved) return
    durationSeconds.value = Math.max(1, Number(saved.durationSeconds) || 300)
    soundOn.value = saved.soundOn !== false
    loopOn.value = Boolean(saved.loopOn)
    loopDelaySeconds.value = Math.max(0, Number(saved.loopDelaySeconds ?? 5) || 0)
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
  if (remainingMs.value <= 0) finishTimer()
}

function clearLoopRestart() {
  clearTimeout(loopTimerId)
  clearInterval(loopTickId)
  loopTimerId = null
  loopTickId = null
  restartInSeconds.value = 0
}

function scheduleLoopRestart() {
  clearLoopRestart()
  const delayMs = loopDelaySeconds.value * 1000
  if (delayMs <= 0) {
    resetTimer()
    startTimer()
    return
  }
  const restartAt = Date.now() + delayMs
  restartInSeconds.value = Math.ceil(delayMs / 1000)
  loopTickId = setInterval(() => {
    restartInSeconds.value = Math.max(0, Math.ceil((restartAt - Date.now()) / 1000))
  }, 200)
  loopTimerId = setTimeout(() => {
    clearLoopRestart()
    resetTimer()
    startTimer()
  }, delayMs)
}

function startTimer() {
  clearLoopRestart()
  if (finished.value || remainingMs.value <= 0) resetTimer()
  ensureAudio()
  running.value = true
  endAt = Date.now() + remainingMs.value
  clearInterval(timerId)
  timerId = setInterval(tick, 100)
}

function pauseTimer() {
  if (running.value) remainingMs.value = Math.max(0, endAt - Date.now())
  running.value = false
  clearInterval(timerId)
}

function toggleTimer() {
  running.value ? pauseTimer() : startTimer()
}

function resetTimer() {
  clearLoopRestart()
  pauseTimer()
  finished.value = false
  flashing.value = false
  remainingMs.value = totalMs.value
}

function finishTimer() {
  pauseTimer()
  remainingMs.value = 0
  finished.value = true
  flashing.value = true
  beep(4)
  setTimeout(() => { flashing.value = false }, 3200)
  if (loopOn.value) scheduleLoopRestart()
}

function adjustTime(seconds) {
  remainingMs.value = Math.max(0, remainingMs.value + seconds * 1000)
  finished.value = false
  if (running.value) endAt = Date.now() + remainingMs.value
}

function setDuration(seconds) {
  durationSeconds.value = Math.max(1, seconds)
  if (!running.value) resetTimer()
  saveSettings()
}

function updateDuration(minutes, seconds) {
  setDuration((Number(minutes) || 0) * 60 + (Number(seconds) || 0))
}

function toggleFullscreen() {
  if (document.fullscreenElement) document.exitFullscreen()
  else document.documentElement.requestFullscreen()
}

function onKeydown(event) {
  if (event.target.matches('input, textarea, select')) return
  if (event.code === 'Space') { event.preventDefault(); toggleTimer() }
  if (event.key.toLowerCase() === 'r') resetTimer()
  if (event.key.toLowerCase() === 'f') toggleFullscreen()
  if (event.key.toLowerCase() === 's') showSetup.value = !showSetup.value
  if (event.key.toLowerCase() === 'h') hideControls.value = !hideControls.value
}

watch([durationSeconds, soundOn, loopOn, loopDelaySeconds], saveSettings)
watch(loopOn, (on) => { if (!on) clearLoopRestart() })

onMounted(() => {
  loadSettings()
  window.addEventListener('keydown', onKeydown)
})

onBeforeUnmount(() => {
  clearInterval(timerId)
  clearLoopRestart()
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <main class="stage" :class="[statusClass, { flashing }]">
    <header class="topbar" v-show="!hideControls">
      <div>
        <p class="eyebrow">Countdown</p>
        <h1>Time remaining</h1>
      </div>
      <div class="top-actions">
        <button @click="showSetup = !showSetup">Set time</button>
        <button @click="toggleFullscreen">Full screen</button>
        <button @click="hideControls = true">Hide controls</button>
      </div>
    </header>

    <section class="display" @click="hideControls && (hideControls = false)">
      <div class="timer">{{ formattedTime }}</div>
      <p class="finished" v-if="finished">Time is up</p>
      <p class="restarting" v-if="finished && loopOn && restartInSeconds > 0">Restarting in {{ restartInSeconds }}</p>
      <div class="progress" aria-hidden="true"><span :style="{ width: `${progress * 100}%` }"></span></div>
    </section>

    <footer class="controls" v-show="!hideControls">
      <button class="primary" @click="toggleTimer">{{ running ? 'Pause' : 'Start' }}</button>
      <button @click="resetTimer">Reset</button>
      <button @click="adjustTime(-60)">-1 min</button>
      <button @click="adjustTime(60)">+1 min</button>
      <label><input type="checkbox" v-model="soundOn" /> Sound</label>
      <label><input type="checkbox" v-model="loopOn" /> Loop</label>
    </footer>

    <aside class="setup" v-if="showSetup && !hideControls">
      <div class="setup-head">
        <h2>Set time</h2>
        <button @click="showSetup = false">Close</button>
      </div>

      <div class="presets">
        <button v-for="minutes in [1, 3, 5, 10, 15, 20, 30]" :key="minutes" @click="setDuration(minutes * 60)">{{ minutes }} min</button>
      </div>

      <div class="custom-time">
        <label>
          <input type="number" min="0" :value="Math.floor(durationSeconds / 60)" @change="updateDuration($event.target.value, durationSeconds % 60)" />
          minutes
        </label>
        <label>
          <input type="number" min="0" max="59" :value="durationSeconds % 60" @change="updateDuration(Math.floor(durationSeconds / 60), $event.target.value)" />
          seconds
        </label>
        <button @click="beep(2)">Test sound</button>
      </div>

      <div class="custom-time">
        <label><input type="checkbox" v-model="loopOn" /> Loop timer</label>
        <label>
          <input type="number" min="0" max="120" v-model.number="loopDelaySeconds" @change="loopDelaySeconds = Math.max(0, Number(loopDelaySeconds) || 0)" />
          seconds before restart
        </label>
      </div>

      <p class="keys">Keys: Space start or pause, R reset, F full screen, S set time, H hide controls.</p>
    </aside>
  </main>
</template>
