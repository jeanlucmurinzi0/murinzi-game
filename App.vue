<template>
  <div>
    <h2>My Simple Game</h2>

    <!-- ── HUD ─────────────────────────────────────────────── -->
    <!-- {{ }} is Vue's way to show reactive data in the HTML  -->
    <p>Score: {{ score }}</p>
    <p>Position: {{ player.x }}, {{ player.y }}</p>

    <!-- ── Canvas ────────────────────────────────────────────── -->
    <!-- ref='canvas' creates a reference so we can use it in JS -->
    <canvas ref="canvas" width="400" height="400"></canvas>
  </div>
</template>


<script setup>
import { ref, onMounted } from 'vue'

// ── Reactive state ─────────────────────────────────────────────
// ref() wraps a value so Vue watches it and updates the UI
// Access the value with .value inside JS (not needed in template)

const canvas = ref(null)               // canvas DOM element
const player = ref({ x: 100, y: 100 }) // player (x, y) position
const score  = ref(0)                  // score counter

// Item starts at a random position on the 400x400 canvas
// We use 380 max so the 10px item stays fully inside the canvas
const item = ref({
  x: Math.random() * 380,
  y: Math.random() * 380
})

// ctx is NOT reactive — it never changes after setup
let ctx


// ── draw() — renders one frame ─────────────────────────────────
// Called ~60 times per second by the game loop below
function draw() {

  // 1. Clear the previous frame completely
  ctx.clearRect(0, 0, 400, 400)

  // 2. Draw background (light gray fill)
  ctx.fillStyle = '#eee'
  ctx.fillRect(0, 0, 400, 400)

  // 3. Draw the collectible item (small red square)
  ctx.fillStyle = 'red'
  ctx.fillRect(item.value.x, item.value.y, 10, 10)

  // 4. Draw the player (larger blue square) on top
  ctx.fillStyle = 'blue'
  ctx.fillRect(player.value.x, player.value.y, 20, 20)
}


// ── move() — handles keyboard input ────────────────────────────
// Runs every time the user presses a key
function move(e) {
  const step = 10  // pixels to move per key press

  // Move player based on which arrow key was pressed
  if (e.key === 'ArrowUp')    player.value.y -= step
  if (e.key === 'ArrowDown')  player.value.y += step
  if (e.key === 'ArrowLeft')  player.value.x -= step
  if (e.key === 'ArrowRight') player.value.x += step

  // ── Boundary clamping ──────────────────────────────────────
  // Math.max(0, ...) stops player going off the left/top edge
  // Math.min(380, ...) stops player going off the right/bottom
  // 380 = 400 (canvas) - 20 (player width/height)
  player.value.x = Math.max(0, Math.min(380, player.value.x))
  player.value.y = Math.max(0, Math.min(380, player.value.y))

  // Each move earns 1 point
  score.value++

  // ── Collision detection (AABB) ─────────────────────────────
  // Check whether the player rectangle overlaps the item rectangle
  //
  //   Player: x, y, width=20, height=20
  //   Item:   x, y, width=10, height=10
  //
  // Overlap happens when ALL four conditions are true:
  //   player left edge   < item right edge   (player.x < item.x + 10)
  //   player right edge  > item left edge    (player.x+20 > item.x)
  //   player top edge    < item bottom edge  (player.y < item.y + 10)
  //   player bottom edge > item top edge     (player.y+20 > item.y)
  if (
    player.value.x      < item.value.x + 10 &&
    player.value.x + 20 > item.value.x      &&
    player.value.y      < item.value.y + 10 &&
    player.value.y + 20 > item.value.y
  ) {
    score.value += 10                    // bonus: +10 points for catching!
    item.value.x = Math.random() * 380  // respawn item at new random x
    item.value.y = Math.random() * 380  // respawn item at new random y
  }
}


// ── loop() — the game loop ──────────────────────────────────────
// requestAnimationFrame tells the browser to call loop() again
// just before the next screen repaint (~60 fps on most screens)
function loop() {
  draw()                         // render this frame
  requestAnimationFrame(loop)    // schedule the next frame
}


// ── onMounted — runs after Vue renders the HTML ─────────────────
// We MUST wait for Vue to mount the <canvas> element before we
// can access it — that is what onMounted guarantees.
onMounted(() => {

  // Get the 2D drawing context from the canvas element
  ctx = canvas.value.getContext('2d')

  // Listen for arrow key presses anywhere on the page
  window.addEventListener('keydown', move)

  // Kick off the 60fps game loop
  loop()
})
</script>


<style>
/* Give the canvas a visible border so we can see its edges */
canvas {
  border: 2px solid black;
}
</style>
