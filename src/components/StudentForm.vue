<template>
  <div class="card">
    <div class="card-body">
      <h5 class="card-title">{{ student ? 'Edit' : 'Add' }} Student</h5>
      <form @submit.prevent="submitForm">
        <div class="mb-3">
          <label for="name" class="form-label">Name</label>
          <input type="text" class="form-control" v-model="student.name" required />
        </div>
        <div class="mb-3">
          <label for="email" class="form-label">Email</label>
          <input type="email" class="form-control" v-model="student.email" required />
        </div>
        <div class="mb-3">
          <label for="course" class="form-label">Course</label>
          <input type="text" class="form-control" v-model="student.course" required />
        </div>
        <button type="submit" class="btn btn-success">Save</button>
        <button type="button" class="btn btn-secondary" @click="$emit('closeForm')">Cancel</button>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    studentData: Object,
  },
  data() {
    return {
      student: this.studentData || {
        id: null,
        name: '',
        email: '',
        course: '',
      },
    };
  },
  methods: {
    submitForm() {
      if (this.student.id) {
        this.$emit('saveStudent', this.student);
      } else {
        this.$emit('saveStudent', { ...this.student, id: Date.now() });
      }
    },
  },
};
</script>
