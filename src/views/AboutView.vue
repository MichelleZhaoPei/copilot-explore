<template>
  <v-container>
    <v-row class="text-center">
      <v-col cols="12">
        <h1 class="text-h3 font-weight-bold mb-4">About</h1>
        <v-card class="mx-auto" max-width="600">
          <v-card-text>
            <p class="text-body-1">
              This is a Vue 3 application built with:
            </p>
            <v-list>
              <v-list-item v-for="(tech, index) in technologies" :key="index">
                <v-list-item-title>{{ tech }}</v-list-item-title>
              </v-list-item>
            </v-list>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
const technologies = [
  'Vue 3',
  'TypeScript',
  'Vuetify 3',
  'Vue Router',
  'Pinia State Management'
]
</script>
