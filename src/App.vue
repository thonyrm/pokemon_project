<script setup>
import PokeTeam from './components/PokeTeam.vue';
import PokeTeamDetail from './components/PokeTeamDetail.vue';
import SearchPokemon from './components/SearchPokemon.vue';

</script>

<template>
  <header style="text-align: center;">
    <h1 style="font-size: 3rem;">My Pokemon Team</h1>
    <h2 style="font-size: 1rem;"> Discover and collect your favorite Pokémon</h2>
  </header>
  <PokeTeam/>
  <SearchPokemon/>
  <PokeTeamDetail/>
</template>

<style>
  body{
    background-color: aquamarine;
    box-sizing: border-box;
    font-family: Arial, Helvetica, sans-serif;
  }
</style>
