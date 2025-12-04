<script>
import Header from './components/Header.vue'
import PropertyCard from './components/PropertyCard.vue'
import propertiesData from './data/properties.js'

export default {
  name: 'App',
  components: { Header, PropertyCard },
  data() {
    return {
      search: '',
      sort: 'low-to-high', // or 'high-to-low'
      properties: propertiesData
    }
  },
  computed: {
    filtered() {
      const q = this.search.trim().toLowerCase()
      if (!q) return this.properties
      return this.properties.filter(p =>
        p.title.toLowerCase().includes(q) ||
        p.location.toLowerCase().includes(q)
      )
    },
    sorted() {
      const arr = [...this.filtered]
      if (this.sort === 'low-to-high') {
        return arr.sort((a,b)=> a.price - b.price)
      } else {
        return arr.sort((a,b)=> b.price - a.price)
      }
    },
    sortLabel() {
      return this.sort === 'low-to-high' ? 'Low → High' : 'High → Low'
    }
  },
  methods: {
    toggleSort() {
      this.sort = this.sort === 'low-to-high' ? 'high-to-low' : 'low-to-high'
    },
    toggleFav(id) {
      const p = this.properties.find(x => x.id === id)
      if (p) p.favourite = !p.favourite
    }
  }
}
</script>
<template>
  <div class="app">
    <Header :count="filtered.length" v-model:search="search" :sort="sort" @toggle-sort="toggleSort"/>
    <main>
      <div class="controls">
        <input v-model="search" placeholder="Search by title or location" />
        <button @click="toggleSort">Sort: {{ sortLabel }}</button>
      </div>

      <section class="grid">
        <PropertyCard
          v-for="prop in sorted"
          :key="prop.id"
          :property="prop"
          @toggle-fav="toggleFav"
        />
      </section>

      <p v-if="sorted.length === 0">No properties match your search.</p>
    </main>
  </div>
</template>


<style>
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 20px;
  margin-top: 20px;
}</style>

