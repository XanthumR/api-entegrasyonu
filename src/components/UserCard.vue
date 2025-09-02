<script setup lang="ts">
import type { User } from "@/types";
import { defineProps } from "vue";

const props = defineProps<{
  user: User;
}>();
</script>

<template>
  <div class="user-card">
    <h2>{{ user.name }}</h2>
    <p><strong>👤 Username:</strong> {{ user.username }}</p>
    <p><strong>📧 Email:</strong> {{ user.email }}</p>
    <p><strong>📞 Phone:</strong> {{ user.phone }}</p>
    <p>
      <strong>🌐 Website:</strong>
      <a :href="'https://' + user.website" target="_blank">{{ user.website }}</a>
    </p>
  </div>
</template>

<style scoped>
.user-card {
  background: #fff;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.user-card:hover {
  transform: scale(1.02);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.12);
}

.user-card h2 {
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
  color: #333;
}

.user-card p {
  margin: 0.25rem 0;
  color: #555;
}

.user-card a {
  color: #1e90ff;
  text-decoration: none;
}

.user-card a:hover {
  text-decoration: underline;
}
</style>
