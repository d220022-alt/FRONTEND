<template>
  <div>
    <h2>📋 Lista de Clientes</h2>
    <table border="1" cellpadding="8">
      <thead>
        <tr>
          <th>ID</th>
          <th>Nombre</th>
          <th>Teléfono</th>
          <th>Correo</th>
          <th>Dirección</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="postgres in postgres" :key="postgres.id_cliente">
          <td>{{ postgres.id_cliente }}</td>
          <td>{{ postgres.nombre }} {{ cliente.apellido }}</td>
          <td>{{ postgres.telefono }}</td>
          <td>{{ postgres.correo }}</td>
          <td>{{ postgres.direccion }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script lang="ts">
import { defineComponent } from "vue";
import axios from "axios";

export default defineComponent({
  name: "ClienteList",
  data() {
    return {
      postgres: [] as any[], 
    };
  },
  mounted() {
    axios
      .get("http://localhost:4000/api/cliente")
      .then((res) => {
        this.postgres = res.data;
      })
      .catch((err) => {
        console.error("❌ Error cargando cliente:", err);
      });
  },
});
</script>

<style scoped>
table {
  border-collapse: collapse;
  width: 80%;
  margin: 20px auto;
}
th {
  background: #1b5629ff;
  color: white;
}
td,
th {
  padding: 8px;
  text-align: left;
}
</style>
