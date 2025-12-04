
<script>
export default {
  name: 'Header',
  props: {
    count: { type: Number, default: 0 },
    search: { type: String, default: '' },
    sort: { type: String, default: 'low-to-high' }
  }
}
</script>
<template>
  <header class="header">
    <h1>Majestic Realms Estates ✨</h1>

    <div class="meta">
      <span>{{ count }} properties</span>
    </div>
  </header>
</template>


<style scoped>
.header {
  padding: 10px 0;
}

h1 {
  color: #ff9ad3;
  font-size: 2rem;
  font-weight: 700;
  font-family: "Cinzel", serif;
  background:  rgb(255, 140, 199);
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.meta {
  font-size: 1rem;
  color: #ff85e7;
}

</style>
