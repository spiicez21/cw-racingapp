<template>
  <div class="racers-holder">
    <!-- Racers -->
    <div
      class="racer-row"
      v-for="(racer, index) in displayRacers"
      :class="{ 'is-player': index === globalStore.activeRace.position - 1 }"
      :key="racer.RacerSource"
    >
      <div class="racer-pos">{{ index + 1 }}</div>
      <div class="racer-name" :class="{ 'player-name': index === globalStore.activeRace.position - 1 }">
        {{ racer.RacerName }}
      </div>
      <div class="racer-status">
        <span v-if="index === 0 && racer.Finished">{{ translate('winner') }}</span>
        <span v-else-if="racer.Finished">{{ translate('finished') }}</span>
        <span v-else-if="index !== globalStore.activeRace.position - 1">
          {{ getTimeDifference(racers[globalStore.activeRace.position - 1], racer) }}
        </span>
      </div>
    </div>

    <!-- Separator + player row when below podium -->
    <template v-if="isPlayerBelowPodium && playerRacer">
      <div class="separator"></div>
      <div class="racer-row is-player" :key="'player-' + playerRacer.RacerSource">
        <div class="racer-pos">{{ globalStore.activeRace.position }}</div>
        <div class="racer-name player-name">{{ playerRacer.RacerName }}</div>
        <div class="racer-status">
          <span v-if="playerRacer.Finished">{{ translate('finished') }}</span>
          <span v-else>{{ getTimeDifference(racers[0], playerRacer) }}</span>
        </div>
      </div>
    </template>

    <!-- Sector Time Panel -->
    <div class="sector-panel">
      <div class="sector-title">SECTOR TIME</div>
      <div class="sector-times">
        <div
          class="sector-item"
          v-for="(time, i) in sectors"
          :key="i"
        >
          <span class="sector-value">{{ msToSector(time) }}</span>
          <div class="sector-bar" :class="getSectorClass(i)"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useGlobalStore } from "@/store/global";
import { ActiveRacer } from "../../store/types";
import { computed } from "vue";
import { translate } from "@/helpers/translate";

const props = defineProps<{
  racers: ActiveRacer[];
}>();

const globalStore = useGlobalStore();

const isPlayerBelowPodium = computed(() => globalStore.activeRace.position > 3);

const displayRacers = computed(() => {
  if (isPlayerBelowPodium.value) {
    return props.racers?.slice(0, 3) || [];
  }
  return props.racers?.slice(0, globalStore.baseData?.data?.hudSettings?.maxPositions || 10) || [];
});

const playerRacer = computed(() => {
  if (!isPlayerBelowPodium.value) return null;
  return props.racers?.[globalStore.activeRace.position - 1];
});

const sectors = computed(() => globalStore.activeRace.sectorTimes || [0, 0, 0]);

const getSectorClass = (index: number) => {
  const current = (globalStore.activeRace.currentSector ?? 1) - 1;
  if (index < current) return 'done';
  if (index === current) return 'active';
  return 'pending';
};

const msToSector = (ms: number): string => {
  if (!ms) return '00:00.000';
  const minutes = Math.floor(ms / 60000);
  const seconds = Math.floor((ms % 60000) / 1000);
  const millis = ms % 1000;
  return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}.${String(millis).padStart(3, '0')}`;
};

const formatTimeDifference = (timeDiffMs: number): string => {
  if (timeDiffMs === 0) return '0.000';
  const isAhead = timeDiffMs > 0;
  const abs = Math.abs(timeDiffMs) / 1000;
  return isAhead ? `+${abs.toFixed(3)}s` : `-${abs.toFixed(3)}s`;
};

const getTimeDifference = (racer1: ActiveRacer, racer2: ActiveRacer) => {
  const c1 = racer1?.CheckpointTimes?.length;
  const c2 = racer2?.CheckpointTimes?.length;
  if (!c1 || !c2) return '';
  const last = Math.min(c1, c2) - 1;
  return formatTimeDifference(racer2.CheckpointTimes[last].time - racer1.CheckpointTimes[last].time);
};
</script>

<style scoped>
.racers-holder {
  position: absolute;
  top: 5vh;
  left: 1em;
  display: flex;
  flex-direction: column;
  gap: 2px;
  font-family: "Poppins", sans-serif;
  text-transform: uppercase;
  pointer-events: none;
}

.racer-row {
  display: flex;
  align-items: stretch;
  min-width: 340px;
  gap: 2px;
}

.racer-pos {
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: rgba(20, 20, 20, 0.92);
  color: #fff;
  font-size: 0.85em;
  font-weight: 300;
  min-width: 30px;
  min-height: 28px;
  flex-shrink: 0;
  border-radius: 2px;
}

.racer-name {
  flex: 1;
  display: flex;
  align-items: center;
  padding: 0 10px;
  background-color: rgba(20, 20, 20, 0.92);
  color: #fff;
  font-size: 0.82em;
  font-weight: 300;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  border-radius: 2px;
}

.racer-row.is-player .racer-name {
  background: linear-gradient(90deg, rgba(20, 20, 20, 0.92) 0%, rgba(100, 0, 100, 0.92) 100%);
}

.racer-status {
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: rgba(20, 20, 20, 0.92);
  color: #fff;
  font-size: 0.78em;
  font-weight: 300;
  min-width: 80px;
  padding: 0 8px;
  text-align: center;
  flex-shrink: 0;
  border-radius: 2px;
}

.separator {
  width: 100%;
  height: 2px;
  background-color: rgba(0, 0, 0, 0.8);
  margin: 4px 0;
}

/* Sector Time Panel */
.sector-panel {
  margin-top: 4px;
  background-color: rgba(20, 20, 20, 0.92);
  border-radius: 2px;
  overflow: hidden;
}

.sector-title {
  text-align: center;
  font-size: 0.7em;
  font-weight: 500;
  letter-spacing: 2px;
  color: #ccc;
  padding: 4px 0 2px;
  border-bottom: 1px solid rgba(255,255,255,0.06);
}

.sector-times {
  display: flex;
  justify-content: stretch;
}

.sector-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 4px 2px 0;
}

.sector-value {
  font-size: 0.72em;
  font-weight: 300;
  color: #fff;
  letter-spacing: 0.5px;
  padding-bottom: 3px;
}

.sector-bar {
  width: 100%;
  height: 3px;
}

.sector-bar.done {
  background-color: #22c55e;
}

.sector-bar.active {
  background-color: #f59e0b;
}

.sector-bar.pending {
  background-color: #ef4444;
}
</style>
