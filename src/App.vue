<template>
  <div id="app">
    <Navigation v-if="usuario" />
    <router-view />
  </div>
</template>

<script>
import Navigation from '@/components/Navigation.vue'
import { mapState } from 'vuex'

export default {
  components: { Navigation },
  computed: {
    ...mapState(['usuario'])
  }
}
</script>
