<script>
export default {
  name: 'PropertyCard',
  props: {
    property: { type: Object, required: true }
  },
  computed: {
    formattedPrice() {
      return this.property.price.toLocaleString()
    }
  }
}
</script>

<template>
  <article class="card">
    <div v-if="property.available" class="ribbon">Not Available</div>
    <div class="imageWrap">
      <img :src="property.image" :alt="property.title" />
    </div>
    <div class="body">
      <h3>{{ property.title }}</h3>
      <p class="meta">{{ property.location }} • {{ property.type }}</p>
      <p class="price">R {{ formattedPrice }}/per night</p>
      <div class="actions">
        <button @click="$emit('toggle-fav', property.id)">
          {{ property.favourite ? '★' : '☆' }} Favourite
        </button>
      </div>
    </div>
  </article>
</template>



<style scoped>
.card {
  border: 2px solid #f5cdf5;
  border-radius: 20px;
  background: #ffffffcc;
  backdrop-filter: blur(6px);
  overflow: hidden;
  transition: 0.3s ease-in-out;
  min-height: 350px;
}

.card:hover {
  transform: translateY(-5px) scale(1.02);
  box-shadow: 0 10px 20px rgb(255, 140, 199);
}

.ribbon {
  background: linear-gradient(45deg, #5d0445, #ffbdf5);
  font-weight: 700;
  padding: 5px 10px;
  border-radius: 8px;
  box-shadow: 0 2px 6px  rgb(255, 140, 199);
}

.meta {
  color: #ff9ad0;
  font-size: 0.9rem;
}

.body{
  color:#ff8ad6
}

.price {
  font-weight: 900;
  font-size: 1.2rem;
  color: #c6426e;
}

.imageWrap {
  width: 100%;
  height: 200px;       
  overflow: hidden;
  position: relative;
}

.imageWrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;   
}

</style>
