<script setup lang="ts">
import { ref, onMounted } from "vue";
import api from "@/api";
import type { User } from "@/types";
import UserCard from "./UserCard.vue";

const users = ref<User[]>([]);
const loading = ref(true);
const error = ref<string | null>(null);

onMounted(async () => {
  try {
    const res = await api.get<User[]>("/users");
    users.value = res.data;
  } catch (err: any) {
    error.value = "Failed to load users!";
  } finally {
    loading.value = false;
  }
});
</script>

<template>
  <div class="user-list">
    <h1>👥 User List</h1>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>

    <div v-else class="grid">
      <UserCard v-for="user in users" :key="user.id" :user="user" />
    </div>
  </div>
</template>

<style scoped>
.user-list {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

.user-list h1 {
  text-align: center;
  font-size: 2rem;
  margin-bottom: 2rem;
  color: #222;
}

.loading,
.error {
  text-align: center;
  font-size: 1.1rem;
  margin-top: 1rem;
}

.error {
  color: #e63946;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
}
</style>
