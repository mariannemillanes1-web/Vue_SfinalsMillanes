<template>
  <div class="container mt-5">
    <h1>Student List</h1>
    <button class="btn btn-primary mb-3" @click="openStudentForm">Add Student</button>

    <student-form v-if="showForm" @saveStudent="saveStudent" @closeForm="closeForm" />

    <student-list :students="students" @editStudent="editStudent" @deleteStudent="deleteStudent" />
  </div>
</template>

<script>
import { ref, onMounted } from 'vue';
import StudentForm from '../components/StudentForm.vue';
import StudentList from '../components/StudentList.vue';
import axios from 'axios';

export default {
  components: {
    StudentForm,
    StudentList,
  },
  setup() {
    const showForm = ref(false);
    const students = ref([]);

    onMounted(() => {
      const storedStudents = JSON.parse(localStorage.getItem('students')) || [];
      if (storedStudents.length === 0) {
        axios.get('https://jsonplaceholder.typicode.com/users')
          .then(response => {
            students.value = response.data.map((user, index) => ({
              id: index + 1,
              name: user.name,
              email: user.email,
              course: 'Computer Science',
            }));
            localStorage.setItem('students', JSON.stringify(students.value));
          });
      } else {
        students.value = storedStudents;
      }
    });

    const openStudentForm = () => {
      showForm.value = true;
    };

    const closeForm = () => {
      showForm.value = false;
    };

    const saveStudent = (student) => {
      students.value.push(student);
      localStorage.setItem('students', JSON.stringify(students.value));
      closeForm();
    };

    const editStudent = (student) => {
      const index = students.value.findIndex(s => s.id === student.id);
      if (index !== -1) {
        students.value[index] = student;
        localStorage.setItem('students', JSON.stringify(students.value));
      }
    };

    const deleteStudent = (studentId) => {
      students.value = students.value.filter(s => s.id !== studentId);
      localStorage.setItem('students', JSON.stringify(students.value));
    };

    return {
      students,
      showForm,
      openStudentForm,
      closeForm,
      saveStudent,
      editStudent,
      deleteStudent,
    };
  },
};
</script>
