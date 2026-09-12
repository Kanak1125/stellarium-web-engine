<template>
  <div class="distance-measurement" v-if="active || firstObject">
    <svg class="distance-measurement-overlay" aria-hidden="true">
      <line v-if="line" :x1="line.x1" :y1="line.y1" :x2="line.x2" :y2="line.y2" />
      <circle v-if="startPoint" :cx="startPoint[0]" :cy="startPoint[1]" r="5" />
      <circle v-if="endPoint" :cx="endPoint[0]" :cy="endPoint[1]" r="5" />
    </svg>

    <v-card v-if="active || secondObject" class="distance-measurement-card" dark>
      <v-card-title class="text-subtitle-1">
        <v-icon left>mdi-ruler</v-icon>
        {{ active && !secondObject ? 'Select a second object' : 'Distance measurement' }}
      </v-card-title>
      <v-card-text>
        <div v-if="firstObject">{{ objectName(firstObject) }}</div>
        <div v-if="secondObject">{{ objectName(secondObject) }}</div>
        <div v-if="measurement" class="measurement-values">
          <div>Angular separation: {{ measurement.angle }}</div>
          <div>3D distance: {{ measurement.au }} AU</div>
          <div>3D distance: {{ measurement.ly }} light years</div>
        </div>
        <div v-if="active && !firstObject" class="grey--text">Click an object to start.</div>
      </v-card-text>
      <v-card-actions>
        <v-btn text small @click="reset">Clear</v-btn>
        <v-btn text small v-if="active" @click="reset">Cancel</v-btn>
      </v-card-actions>
    </v-card>
  </div>
</template>

<script>
import swh from '@/assets/sw_helpers.js'

export default {
  data: function () {
    return {
      active: false,
      firstObject: null,
      secondObject: null,
      cursor: null,
      startPoint: null,
      endPoint: null
    }
  },
  computed: {
    line: function () {
      if (!this.startPoint || !this.endPoint) return null
      return { x1: this.startPoint[0], y1: this.startPoint[1], x2: this.endPoint[0], y2: this.endPoint[1] }
    },
    measurement: function () {
      if (!this.firstObject || !this.secondObject) return null
      const a = this.position(this.firstObject)
      const b = this.position(this.secondObject)
      if (!a || !b) return null
      const an = Math.sqrt(a[0] * a[0] + a[1] * a[1] + a[2] * a[2])
      const bn = Math.sqrt(b[0] * b[0] + b[1] * b[1] + b[2] * b[2])
      if (!an || !bn) return null
      const dot = (a[0] * b[0] + a[1] * b[1] + a[2] * b[2]) / (an * bn)
      const angle = Math.acos(Math.max(-1, Math.min(1, dot)))
      const dx = a[0] - b[0]
      const dy = a[1] - b[1]
      const dz = a[2] - b[2]
      const au = Math.sqrt(dx * dx + dy * dy + dz * dz)
      const auToLy = swh.astroConstants.ERFA_AULT / swh.astroConstants.ERFA_DAYSEC / swh.astroConstants.ERFA_DJY
      return {
        angle: this.formatAngle(angle),
        au: au.toPrecision(6),
        ly: (au * auToLy).toPrecision(6)
      }
    }
  },
  mounted: function () {
    this.$stel.on('click', this.onSkyClick)
    this.canvas = document.getElementById('stel-canvas')
    this.canvas.addEventListener('mousemove', this.onMouseMove)
    this.refreshProjection()
  },
  beforeDestroy: function () {
    if (this.canvas) this.canvas.removeEventListener('mousemove', this.onMouseMove)
    if (this.animationFrame) window.cancelAnimationFrame(this.animationFrame)
  },
  methods: {
    setActive: function (value) {
      if (value) {
        this.firstObject = null
        this.secondObject = null
        this.cursor = null
        this.startPoint = null
        this.endPoint = null
      }
      this.active = value
    },
    reset: function () {
      this.active = false
      this.$store.commit('setValue', { varName: 'distanceMeasurement', newValue: false })
      this.firstObject = null
      this.secondObject = null
      this.cursor = null
      this.startPoint = null
      this.endPoint = null
    },
    onSkyClick: function () {
      if (!this.active) return false
      // The engine applies its normal selection immediately after this callback.
      setTimeout(() => {
        const object = this.$stel.core.selection
        if (!object) return
        if (!this.firstObject) {
          this.firstObject = object
          this.updatePoints()
        } else if (!this.secondObject && object.v !== this.firstObject.v) {
          this.secondObject = object
          this.active = false
          this.$store.commit('setValue', { varName: 'distanceMeasurement', newValue: false })
          this.updatePoints()
        }
      }, 0)
      return false
    },
    onMouseMove: function (event) {
      if (!this.active || !this.firstObject) return
      const rect = this.canvas.getBoundingClientRect()
      this.cursor = [event.clientX - rect.left, event.clientY - rect.top]
      this.updatePoints()
    },
    refreshProjection: function () {
      if (this.firstObject && (this.active || this.secondObject)) this.updatePoints()
      this.animationFrame = window.requestAnimationFrame(this.refreshProjection)
    },
    updatePoints: function () {
      if (this.firstObject) this.startPoint = this.project(this.firstObject)
      this.endPoint = this.secondObject ? this.project(this.secondObject) : this.cursor
    },
    project: function (object) {
      const pos = object.getInfo('radec', this.$stel.core.observer)
      return pos ? this.$stel.projectToScreen(this.$stel.FRAME_ICRF, pos) : null
    },
    position: function (object) {
      const pos = object.getInfo('radec', this.$stel.core.observer)
      const distance = object.getInfo('distance', this.$stel.core.observer)
      if (!pos || !isFinite(distance) || !distance) return null
      const norm = Math.sqrt(pos[0] * pos[0] + pos[1] * pos[1] + pos[2] * pos[2])
      if (!norm) return null
      return [pos[0] * distance / norm, pos[1] * distance / norm, pos[2] * distance / norm]
    },
    objectName: function (object) {
      return object.id || object.designations()[0] || 'Unknown object'
    },
    formatAngle: function (angle) {
      const degrees = angle * 180 / Math.PI
      if (degrees < 1) return (degrees * 60).toFixed(2) + ' arcmin'
      return degrees.toFixed(4) + '°'
    }
  }
}
</script>

<style scoped>
.distance-measurement { position: absolute; inset: 0; pointer-events: none; z-index: 10; }
.distance-measurement-overlay { position: absolute; width: 100%; height: 100%; overflow: visible; }
.distance-measurement-overlay line { stroke: #ffcc66; stroke-width: 2; stroke-dasharray: 7 5; }
.distance-measurement-overlay circle { fill: #ffcc66; stroke: #171221; stroke-width: 2; }
.distance-measurement-card { pointer-events: auto; position: absolute; top: 56px; right: 12px; width: 290px; }
.measurement-values { margin-top: 12px; line-height: 1.8; }
</style>
