<template>
  <div class="list-group">
    <div
      class="list-group-item list-group-item-action"
      v-for="student in students"
      :key="student.id"
    >
      <div class="d-flex justify-content-between">
        <div>
          <strong>{{ student.name }}</strong> - {{ student.course }}
        </div>
        <div>
          <button class="btn btn-warning" @click="editStudent(student)">Edit</button>
          <button class="btn btn-danger" @click="deleteStudent(student.id)">Delete</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    students: Array,
  },
  methods: {
    editStudent(student) {
      this.$emit('editStudent', student);
    },
    deleteStudent(id) {
      this.$emit('deleteStudent', id);
    },
  },
};
</script>
