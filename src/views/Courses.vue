<template>
    <div class="page-container">
      <header>
        <h2>📚 Course List</h2>
        <p>❤️ ถูกใจแล้ว {{ numFavorites }} คอร์ส</p>
      </header>
  
      <div class="form-section">
        <label>ชื่อผู้ใช้:</label>
        <!-- TODO: v-model username -->
        <input placeholder="กรอกชื่อของคุณ" v-model="username" />
      </div>
  
      <div class="course-list">
        <CourseCard
          v-for="course in courses"
          :key="course.id"
          :course="course"
          :disabled="!username"
        />
      </div>
    </div>
  </template>
  
<script setup>
import { ref, onMounted, computed } from "vue";
import { storeToRefs } from "pinia";
import CourseCard from "../components/CourseCard.vue";
import axios from "axios";
import { useFavoriteStore } from "../store/favorite";

const courses = ref([]);
const favoriteStore = useFavoriteStore();
const { username, favorites } = storeToRefs(favoriteStore);
const numFavorites = computed(() => favorites.value.length);

onMounted(async () => {
  const { data } = await axios.get("https://fakestoreapi.com/products");
  courses.value = data;
});

  </script>
  
  <style scoped>
  .page-container {
    max-width: 600px;
    margin: auto;
    text-align: center;
  }
  .course-list {
    margin-top: 24px;
  }
  </style>