<template>
  <div class="arrows-wrapper" v-if="checkpoints.length > 0">
    <div class="arrows-row">
      <div
        v-for="(cp, i) in checkpoints"
        :key="cp.index"
        class="arrow-card"
        :class="i === 0 ? 'card-primary' : 'card-secondary'"
      >
        <svg viewBox="0 0 48 48" class="arrow-svg" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <marker :id="`tip${i}`" markerWidth="4" markerHeight="4" refX="2" refY="2" orient="auto">
              <path d="M 0 0 L 4 2 L 0 4 Z" fill="white"/>
            </marker>
          </defs>

          <!-- FINISH: flag only, no pole -->
          <template v-if="cp.isFinish">
            <rect x="6"  y="10" width="9" height="9" fill="white"/>
            <rect x="15" y="10" width="9" height="9" fill="rgba(255,255,255,0.15)"/>
            <rect x="24" y="10" width="9" height="9" fill="white"/>
            <rect x="33" y="10" width="9" height="9" fill="rgba(255,255,255,0.15)"/>
            <rect x="6"  y="19" width="9" height="9" fill="rgba(255,255,255,0.15)"/>
            <rect x="15" y="19" width="9" height="9" fill="white"/>
            <rect x="24" y="19" width="9" height="9" fill="rgba(255,255,255,0.15)"/>
            <rect x="33" y="19" width="9" height="9" fill="white"/>
            <rect x="6"  y="28" width="9" height="9" fill="white"/>
            <rect x="15" y="28" width="9" height="9" fill="rgba(255,255,255,0.15)"/>
            <rect x="24" y="28" width="9" height="9" fill="white"/>
            <rect x="33" y="28" width="9" height="9" fill="rgba(255,255,255,0.15)"/>
          </template>

          <!-- STRAIGHT -->
          <template v-else-if="arrowType(cp.angle) === 'straight'">
            <path d="M 24 42 L 24 10" stroke="white" stroke-width="4.5" stroke-linecap="round" fill="none" :marker-end="`url(#tip${i})`"/>
          </template>

          <!-- 45° RIGHT -->
          <template v-else-if="arrowType(cp.angle) === 'slight-right'">
            <path d="M 13 42 L 38 9" stroke="white" stroke-width="4.5" stroke-linecap="round" fill="none" :marker-end="`url(#tip${i})`"/>
          </template>

          <!-- 45° LEFT -->
          <template v-else-if="arrowType(cp.angle) === 'slight-left'">
            <path d="M 35 42 L 10 9" stroke="white" stroke-width="4.5" stroke-linecap="round" fill="none" :marker-end="`url(#tip${i})`"/>
          </template>

          <!-- 90° RIGHT -->
          <template v-else-if="arrowType(cp.angle) === 'right'">
            <path d="M 16 42 L 16 22 Q 16 11 27 11 L 40 11" stroke="white" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" fill="none" :marker-end="`url(#tip${i})`"/>
          </template>

          <!-- 90° LEFT -->
          <template v-else-if="arrowType(cp.angle) === 'left'">
            <path d="M 32 42 L 32 22 Q 32 11 21 11 L 8 11" stroke="white" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" fill="none" :marker-end="`url(#tip${i})`"/>
          </template>

          <!-- U-TURN RIGHT -->
          <template v-else-if="arrowType(cp.angle) === 'uturn-right'">
            <path d="M 14 42 L 14 20 Q 14 7 26 7 Q 38 7 38 20 L 38 36" stroke="white" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" fill="none" :marker-end="`url(#tip${i})`"/>
          </template>

          <!-- U-TURN LEFT -->
          <template v-else-if="arrowType(cp.angle) === 'uturn-left'">
            <path d="M 34 42 L 34 20 Q 34 7 22 7 Q 10 7 10 20 L 10 36" stroke="white" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" fill="none" :marker-end="`url(#tip${i})`"/>
          </template>

        </svg>

        <div class="dist-label">{{ cp.distance }}m</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";
import { useGlobalStore } from "@/store/global";

const globalStore = useGlobalStore();
const checkpoints = computed(() => globalStore.activeRace.upcomingCheckpoints ?? []);

type ArrowType = 'straight' | 'slight-right' | 'slight-left' | 'right' | 'left' | 'uturn-right' | 'uturn-left';

const arrowType = (deg: number): ArrowType => {
  const a = Math.abs(deg);
  const r = deg >= 0;
  if (a < 20)  return 'straight';
  if (a < 67)  return r ? 'slight-right' : 'slight-left';
  if (a < 120) return r ? 'right' : 'left';
  return r ? 'uturn-right' : 'uturn-left';
};
</script>

<style scoped>
.arrows-wrapper {
  position: fixed;
  top: 3vh;
  left: 50%;
  transform: translateX(-50%);
  pointer-events: none;
  font-family: "Poppins", sans-serif;
  text-transform: uppercase;
}

.arrows-row {
  display: flex;
  gap: 20px;
  align-items: flex-end;
}

.arrow-card {
  position: relative;
  background-color: rgba(38, 38, 38, 0.9);
  border-radius: 3px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 56px;
  height: 56px;
  gap: 0;
}

.card-secondary {
  width: 46px;
  height: 46px;
  opacity: 0.35;
}

.arrow-svg {
  width: 76%;
  height: 76%;
  flex-shrink: 0;
}

.dist-label {
  font-size: 0.44em;
  font-weight: 300;
  letter-spacing: 0.8px;
  color: rgba(255, 255, 255, 0.5);
  margin-top: -2px;
  padding-bottom: 3px;
}
</style>
