<template>
  <div class="drift">
    <div class="hud-layout">

      <div class="top-row">
        <div class="stat-box">
          <span class="stat-value">{{ globalStore.driftData?.latestDriftScore ?? 0 }}</span>
          <span class="stat-label">{{ translate('latest') }}</span>
        </div>
        <div class="stat-box">
          <span class="stat-value">{{ globalStore.driftData?.driftAngle ?? 0 }}°</span>
          <span class="stat-label">{{ translate('angle') }}</span>
        </div>
        <div class="stat-box accent">
          <span class="stat-value">x{{ globalStore.driftData?.multiplier ?? 1 }}</span>
          <span class="stat-label">{{ translate('multiplier') }}</span>
        </div>
      </div>

      <div class="bar-track">
        <div
          class="bar-fill"
          :class="{ maxed: globalStore.driftData?.multiplier === 10 }"
          :style="{ width: barPercent + '%' }"
        />
      </div>

      <div class="score-row">
        <span class="score" :class="{ bump: bumpValues }">
          {{ (globalStore.driftData?.score || 0).toLocaleString() }}
        </span>
      </div>

    </div>
  </div>
</template>

<script setup lang="ts">
import { useGlobalStore } from "@/store/global";
import { ref, watch, computed } from "vue";
import { translate } from "@/helpers/translate";
const globalStore = useGlobalStore();

const bumpValues = ref(false);

watch(
  () => globalStore.driftData?.score ?? 0,
  (newVal, oldVal) => {
    if (newVal === oldVal) return;
    bumpValues.value = true;
    setTimeout(() => (bumpValues.value = false), 360);
  }
);

const barPercent = computed(() =>
  globalStore.driftData?.multiplier === 10
    ? 100
    : (globalStore.driftData?.multiplierPercent ?? 0)
);
</script>

<style scoped>
.drift {
  position: absolute;
  pointer-events: none;
  top: 5vh;
  left: 0;
  z-index: 10;
  width: 100vw;
  display: flex;
  justify-content: center;
  font-family: "Teko", sans-serif;
  font-optical-sizing: auto;
  text-transform: uppercase;
  color: #ffffffc7;
}

.hud-layout {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  gap: 3px;
  min-width: 18em;
}

/* ── Stat boxes ── */
.top-row {
  display: flex;
  gap: 3px;
}

.stat-box {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: rgba(0, 0, 0, 0.55);
  border-top: 2px solid rgba(255, 255, 255, 0.15);
  padding: 0.2em 0.6em;
}

.stat-box.accent {
  border-top-color: var(--primary);
  box-shadow: 0 -1px 8px color-mix(in srgb, var(--primary) 40%, transparent);
}

.stat-value {
  font-size: 1.5em;
  line-height: 1;
  text-shadow: 1px 1px 18px black;
}

.stat-label {
  font-size: 0.55em;
  opacity: 0.7;
  line-height: 1.2;
}

/* ── Multiplier bar ── */
.bar-track {
  height: 4px;
  background: rgba(255, 255, 255, 0.12);
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  background: var(--primary);
  box-shadow: 0 0 8px var(--primary);
  transition: width 0.25s ease;
}

.bar-fill.maxed {
  animation: glow-pulse 0.7s ease-in-out infinite alternate;
}

@keyframes glow-pulse {
  from { box-shadow: 0 0 6px var(--primary); }
  to   { box-shadow: 0 0 18px var(--primary), 0 0 6px #fff; }
}

/* ── Main score ── */
.score-row {
  display: flex;
  justify-content: center;
  background: rgba(0, 0, 0, 0.55);
  padding: 0 0.4em;
}

.score {
  font-size: 3.2em;
  line-height: 1;
  text-shadow: 1px 1px 18px black;
  display: inline-block;
  transform-origin: center;
}

.score.bump {
  animation: value-bounce 360ms cubic-bezier(0.22, 1, 0.36, 1);
}

@keyframes value-bounce {
  0%   { transform: scale(1); }
  30%  { transform: scale(1.06); }
  60%  { transform: scale(0.98); }
  100% { transform: scale(1); }
}
</style>
