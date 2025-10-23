<template>
  <div class="container mt-5">
    <h2>Student Details</h2>
    <div v-if="student">
      <div class="card">
        <div class="card-body">
          <h5 class="card-title">{{ student.name }}</h5>
          <p class="card-text"><strong>Email:</strong> {{ student.email }}</p>
          <p class="card-text"><strong>Course:</strong> {{ student.course }}</p>
          <p class="card-text"><strong>ID:</strong> {{ student.id }}</p>
          <router-link to="/" class="btn btn-primary">Back to List</router-link>
        </div>
      </div>
    </div>
    <div v-else>
      <p>Loading student details...</p>
    </div>
  </div>
</template>

<script>
import { ref, onMounted } from 'vue';
import { useRoute } from 'vue-router';

export default {
  name: 'StudentDetails',
  setup() {
    const route = useRoute();
    const student = ref(null);
    const students = JSON.parse(localStorage.getItem('students')) || [];

    onMounted(() => {
      const studentId = parseInt(route.params.id, 10);
      student.value = students.find(s => s.id === studentId);
    });

    return {
      student,
    };
  },
};
</script>

<style scoped>
.card {
  max-width: 500px;
  margin: 0 auto;
}
</style>
