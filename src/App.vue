<!-- App.vue -->
<template>
  <div class="container">
    <h1>Data Cuaca Jakarta</h1>

    <p v-if="loading">Memuat data cuaca...</p>
    <p v-if="error" class="error">{{ error }}</p>

    <table v-if="weatherData.length">
      <thead>
        <tr>
          <th>Waktu</th>
          <th>Suhu (°C)</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(item, index) in weatherData" :key="index">
          <td>{{ formatDate(item.time) }}</td>
          <td>{{ item.temperature }} °C</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      weatherData: [],
      loading: true,
      error: null,
    };
  },

  methods: {
    async fetchWeather() {
      try {
        const response = await fetch(
          "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m"
        );

        const data = await response.json();

        // Gabungkan time dan temperature ke dalam array object
        this.weatherData = data.hourly.time.map((time, index) => ({
          time: time,
          temperature: data.hourly.temperature_2m[index],
        }));

        this.loading = false;
      } catch (err) {
        this.error = "Gagal mengambil data cuaca";
        this.loading = false;
      }
    },

    formatDate(dateString) {
      const date = new Date(dateString);

      return date.toLocaleString("id-ID", {
        dateStyle: "medium",
        timeStyle: "short",
      });
    },
  },

  mounted() {
    this.fetchWeather();
  },
};
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background-color: #f4f6f9;
  margin: 0;
  padding: 20px;
}

.container {
  max-width: 900px;
  margin: auto;
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

h1 {
  text-align: center;
  color: #333;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}

th {
  background-color: #3498db;
  color: white;
  padding: 12px;
}

td {
  padding: 10px;
  border-bottom: 1px solid #ddd;
}

tr:hover {
  background-color: #f1f1f1;
}

.error {
  color: red;
  text-align: center;
}
</style>