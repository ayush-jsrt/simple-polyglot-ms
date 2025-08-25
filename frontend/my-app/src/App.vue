<template>
  <div class="p-6 max-w-xl mx-auto">
    <h1 class="text-2xl font-bold mb-4">User Management</h1>

    <!-- Form -->
    <form @submit.prevent="handleSubmit" class="mb-6 space-y-2">
      <input
        v-model="form.name"
        type="text"
        placeholder="Name"
        class="border p-2 w-full"
        required
      />
      <input
        v-model="form.email"
        type="email"
        placeholder="Email"
        class="border p-2 w-full"
        required
      />
      <button
        type="submit"
        class="bg-blue-500 text-white px-4 py-2 rounded"
      >
        {{ form.id ? "Update User" : "Add User" }}
      </button>
    </form>

    <!-- Users List -->
    <ul class="space-y-2">
      <li
        v-for="u in users"
        :key="u.id"
        class="flex justify-between items-center border p-2"
      >
        <span>{{ u.name }} — {{ u.email }}</span>
        <div class="space-x-2">
          <button
            @click="handleEdit(u)"
            class="bg-yellow-500 text-white px-2 py-1 rounded"
          >
            Edit
          </button>
          <button
            @click="handleDelete(u.id)"
            class="bg-red-500 text-white px-2 py-1 rounded"
          >
            Delete
          </button>
        </div>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const API_URL = "http://54.165.147.38:8080/api/users";

const users = ref([]);
const form = ref({ id: null, name: "", email: "" });

// Fetch all users
const fetchUsers = async () => {
  try {
    const res = await axios.get(API_URL);
    users.value = res.data;
  } catch (err) {
    console.error("Error fetching users:", err);
  }
};

onMounted(() => {
  fetchUsers();
});

// Add or Update
const handleSubmit = async () => {
  try {
    if (form.value.id) {
      await axios.put(`${API_URL}/${form.value.id}`, form.value);
    } else {
      await axios.post(API_URL, form.value);
    }
    form.value = { id: null, name: "", email: "" };
    fetchUsers();
  } catch (err) {
    console.error("Error saving user:", err);
  }
};

// Edit
const handleEdit = (user) => {
  form.value = { ...user };
};

// Delete
const handleDelete = async (id) => {
  try {
    await axios.delete(`${API_URL}/${id}`);
    fetchUsers();
  } catch (err) {
    console.error("Error deleting user:", err);
  }
};
</script>

<style>
body {
  font-family: sans-serif;
}
</style>
