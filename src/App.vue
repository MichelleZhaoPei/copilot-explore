<script setup lang="ts">
// Component is now using Vuetify and Vue Router
</script>

<template>
  <v-app>
    <v-app-bar app>
      <v-app-bar-title>Vue 3 + TypeScript + Vuetify</v-app-bar-title>
      <v-spacer></v-spacer>
      <v-btn to="/" text>Home</v-btn>
      <v-btn to="/about" text>About</v-btn>
    </v-app-bar>

    <v-main>
      <router-view></router-view>
    </v-main>
  </v-app>
</template>

<style>
/* Global styles can be added here */
</style>
