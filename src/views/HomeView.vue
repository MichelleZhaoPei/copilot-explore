<template>
  <v-container>
    <v-row class="text-center">
      <v-col cols="12">
        <h1 class="text-h3 font-weight-bold mb-4">
          Welcome to Your Vue.js + TypeScript App
        </h1>
        
        <v-card class="mx-auto" max-width="400">
          <v-card-text>
            <div class="text-h4 text-center">
              {{ count }}
            </div>
            <v-row justify="center" class="mt-4">
              <v-col cols="auto">
                <v-btn
                  color="primary"
                  @click="counterStore.increment()"
                >
                  Increment
                </v-btn>
              </v-col>
              <v-col cols="auto">
                <v-btn
                  color="secondary"
                  @click="counterStore.decrement()"
                >
                  Decrement
                </v-btn>
              </v-col>
            </v-row>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const counterStore = useCounterStore()
const { count } = storeToRefs(counterStore)
</script>
