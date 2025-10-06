<template>
  <div class="dog-app">
    <h1>🐕 Mini App de Perritos</h1>
    <button @click="getDogs">Cargar Perritos</button>

    <div v-if="loading">Cargando perritos...</div>

    <div v-else class="dog-list">
      <div v-for="dog in dogs" :key="dog.id" class="dog-card">
        <img :src="dog.url" alt="perrito" />
        <div v-if="dog.breeds && dog.breeds.length">
          <h3>{{ dog.breeds[0].name }}</h3>
          <p><strong>Temperamento:</strong> {{ dog.breeds[0].temperament }}</p>
          <p><strong>Peso:</strong> {{ dog.breeds[0].weight.metric }} kg</p>
        </div>
        <div v-else>
          <p>Raza desconocida</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"

const dogs = ref([])
const loading = ref(false)

const API_KEY = "live_B0coX4J8V6BMmHbfFXJJR29MxNf5x8AIFajZkddgW8CYN56of69EdFsNj6XBKcI5I"  // 🔑 API key de TheDogAPI

const getDogs = async () => {
  loading.value = true
  try {
    const res = await fetch("https://api.thedogapi.com/v1/images/search?limit=6&has_breeds=1", {
      headers: {
        "x-api-key": API_KEY
      }
    })
    const data = await res.json()
    dogs.value = data
  } catch (error) {
    console.error("Error al cargar perritos:", error)
  } finally {
    loading.value = false
  }
}
</script>

<style>
.dog-app {
  text-align: center;
  font-family: sans-serif;
}

button {
  margin: 20px 0;
  padding: 10px 15px;
  font-size: 1rem;
  cursor: pointer;
}

.dog-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.dog-card {
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 15px;
  background: #fafafa;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.dog-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 10px;
}
</style>
