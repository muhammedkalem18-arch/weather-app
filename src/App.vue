<script setup>
import { ref, watch } from 'vue'; 

const kosul = ref(false);
const sıcaklık = ref('');
const text = ref('');
const notfound = ref('');

watch(text, () => {
  kosul.value = false;
  notfound.value = '';
});

const vericek = async () => {
  if (!text.value.trim()) return;

  try {
    const res = await fetch(`https://geocoding-api.open-meteo.com/v1/search?name=${text.value}`);
    const data = await res.json();

    if (!data.results) {
      notfound.value = 'Şehir bulunamadı';
      return;
    }

    const lat = data.results[0].latitude;
    const lon = data.results[0].longitude;

    const weatherURL = await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current_weather=true`);
    const weatherData = await weatherURL.json();
    
    sıcaklık.value = weatherData.current_weather.temperature;
    kosul.value = true;
  } catch (error) {
    notfound.value = 'Hata oluştu!';
  }
}
</script>

<template>
  <div class="app">
    <h1>Weather App</h1>
    <p><strong>Şehir giriniz:</strong></p>
    
    <input 
      v-model="text" 
      type="text" 
      placeholder="Örn: İstanbul" 
      @keyup.enter="vericek"
    />
    
    <button @click="vericek">ARA</button>

    
    <div class="info-area">
      <template v-if="kosul">
        <h2 class="city-name">{{ text }}</h2>
        <h2 class="temp">{{ sıcaklık }}°C</h2>
      </template>
      <h2 v-if="notfound" class="error">{{ notfound }}</h2>
    </div>
  </div>
</template>

<style>

* {
  box-sizing: border-box;
}

body {
  background-color: lime;
  margin: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.app {
  background-color: blueviolet;
  width: 400px; 
  height: 450px;
  
  border-radius: 15px;
  box-shadow: 4px 6px 15px rgba(0,0,0,0.5);
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  color: white;
  font-family: 'Segoe UI', Tahoma, sans-serif;
  overflow: hidden; 
}

.info-area {
  margin-top: 20px;
  height: 150px; 
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
}

input {
  margin-top: 10px;
  width: 80%;
  padding: 12px;
  border-radius: 10px;
  border: 2px solid black;
  outline: none;
}

button {
  margin-top: 15px;
  font-weight: bold;
  width: 80%;
  background-color: white;
  border: 2px solid black;
  padding: 10px;
  border-radius: 10px;
  cursor: pointer;
  transition: 0.2s;
}

button:active {
  transform: scale(0.98);
}

h2 {
  margin: 5px 0;
  font-size: 24px;
  color: black;
  text-transform: uppercase;
}

.error {
  color: yellow;
  font-size: 18px;
}
</style>