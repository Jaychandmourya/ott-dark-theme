<script setup lang="ts">
import { IconPlayerPlayFilled, IconArrowNarrowLeft, IconArrowNarrowRight, IconPlus, IconThumbUp, IconVolume } from '@tabler/icons-vue';
import Movie from '../components/movies-shows/Movie.vue';
import Show from '../components/movies-shows/Show.vue'
import FreeTrialSection from '../components/FreeTrialSection'
</script>

<template>
  <section class="w-full text-white pt-42.5! px-40.5">
    <!-- Hero section -->
    <div class="w-full flex gap-12.5 flex-col justify-end items-center bg-[url('~/assets/images/movies-shows/movie-show-hero.png')] bg-cover bg-center h-208.75 pt-12.5 pb-5 px-12.5 rounded-xl">
      <div class="flex flex-col gap-7.5">
        <div class="text-white flex flex-col justify-center items-center gap-1">
          <h1 class="text-[38px] font-bold leading-[150%]">Avengers : Endgame</h1>
          <p class="text-[#999999] text-lg font-medium max-w-298.5 text-center">With the help of remaining allies, the Avengers must assemble once more in order to undo Thanos's actions and undo the chaos to the universe, no matter what consequences may be in store, and no matter who they face... Avenge the fallen.</p>
        </div>
        <div class="flex gap-5 justify-center">
          <button class="flex text-lg font-semibold bg-[#E50000] px-6 py-3.5 rounded-lg"><IconPlayerPlayFilled/>Play Now</button>
          <button class="flex bg-[#0F0F0F] border border-[#262626] p-3.5 rounded-lg"><IconPlus size="28"/></button>
          <button class="flex bg-[#0F0F0F] border border-[#262626] p-3.5 rounded-lg"><IconThumbUp size="28"/></button>
          <button class="flex bg-[#0F0F0F] border border-[#262626] p-3.5 rounded-lg"><IconVolume size="28"/></button>
        </div>
      </div>
      <div class="flex justify-between items-center w-full">
        <button class="flex bg-[#0F0F0F] border border-[#262626] p-3.5 rounded-lg"><IconArrowNarrowLeft size="28"/></button>
        <img src="~/assets/images/progress-indicators.png"/>
        <button class="flex bg-[#0F0F0F] border border-[#262626] p-3.5 rounded-lg"><IconArrowNarrowRight size="28"/></button>
      </div>
    </div>

    <!-- Movies section -->
    <div class="mt-25">
      <Movie/>
    </div>

    <!-- Movies section -->
    <div class="mt-25">
      <Show/>
    </div>

    <div class="mt-25">
      <FreeTrialSection/>
    </div>
  </section>
</template>