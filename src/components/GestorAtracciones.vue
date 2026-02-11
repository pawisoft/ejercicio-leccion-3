<script setup>
import { ref } from 'vue'

// Estado del formulario
const form = ref({
  nombre: '',
  capacidad: null,
  ambiente: '',
  intensidad: '',
  operativa: false,
  descripcion: ''
})

// Lista de atracciones
const atracciones = ref([])

// Guardar atracción
function guardarAtraccion() {
  atracciones.value.push({ ...form.value })
  //resetear el formulario
  form.value = {
    nombre: '',
    capacidad: null,
    ambiente: '',
    intensidad: '',
    operativa: false,
    descripcion: ''
  }
}

// Eliminar atracción
function eliminarAtraccion(index) {
  atracciones.value.splice(index, 1)
}
</script>

<template>
  <div class="container mt-4">
    <h2 class="mb-3">🚀 Gestor de Atracciones Interstellar Fun Inc. 🚀</h2>

    <!-- Formulario -->
    <form @submit.prevent="guardarAtraccion" class="mb-4">
      <div class="mb-3">
        <label class="form-label">Nombre de la atracción</label>
        <input type="text" class="form-control"
               v-model.trim="form.nombre" />
      </div>

      <div class="mb-3">
        <label class="form-label">Capacidad de personas</label>
        <input type="number" class="form-control"
               v-model.number="form.capacidad" />
      </div>

      <div class="mb-3">
        <label class="form-label">Tipo de ambiente</label>
        <select class="form-select" v-model="form.ambiente">
          <option disabled value="">Seleccione...</option>
          <option>Gravedad Cero</option>
          <option>Acuático</option>
          <option>Terror Espacial</option>
        </select>
      </div>

      <div class="mb-3">
        <label class="form-label">Nivel de intensidad</label><br />
        <div class="form-check form-check-inline">
          <input class="form-check-input" type="radio" value="Suave"
                 v-model="form.intensidad" />
          <label class="form-check-label">Suave</label>
        </div>
        <div class="form-check form-check-inline">
          <input class="form-check-input" type="radio" value="Moderado"
                 v-model="form.intensidad" />
          <label class="form-check-label">Moderado</label>
        </div>
        <div class="form-check form-check-inline">
          <input class="form-check-input" type="radio" value="Extremo"
                 v-model="form.intensidad" />
          <label class="form-check-label">Extremo</label>
        </div>
      </div>

      <div class="mb-3 form-check">
        <input type="checkbox" class="form-check-input"
               v-model="form.operativa" />
        <label class="form-check-label">¿Está operativa?</label>
      </div>

      <div class="mb-3">
        <label class="form-label">Descripción</label>
        <textarea class="form-control" rows="3"
                  v-model="form.descripcion"></textarea>
      </div>

      <button type="submit" class="btn btn-primary"
              :disabled="!form.nombre">
        Registrar Atracción
      </button>
    </form>

    <!-- Tabla -->
    <div v-if="atracciones.length === 0" class="alert alert-warning">
      No hay atracciones registradas.
    </div>

    <table v-else class="table table-striped">
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Capacidad de personas</th>
          <th>Ambiente</th>
          <th>Intensidad de la atracción</th>
          <th>Operativa</th>
          <th>Descripción</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(atraccion, index) in atracciones" :key="index">
          <td>{{ atraccion.nombre }}</td>
          <td>{{ atraccion.capacidad }}</td>
          <td>{{ atraccion.ambiente }}</td>
          <td>{{ atraccion.intensidad }}</td>
          <td>{{ atraccion.operativa ? 'Sí' : 'No' }}</td>
          <td>{{ atraccion.descripcion }}</td>
          <td>
            <button class="btn btn-danger btn-sm"
                    @click="eliminarAtraccion(index)">
              Eliminar
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
h2 {
  font-family: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', Arial, sans-serif;
  margin-left: 20%;
}
.mb-3 {
    color: #46a7c0;
}
</style>