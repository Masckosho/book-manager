<template>
  <div class="book-card" :class="{ completed: book.completed, favorite: book.favorite }">
    <div class="book-info">
      <div class="book-title-row">
        <h3>{{ book.title }}</h3>
        <span class="favorite-badge" v-if="book.favorite">❤️ Избранное</span>
      </div>
      <p class="author">{{ book.author }}</p>
      <span class="genre">{{ book.genre }}</span>
    </div>

    <div class="book-actions">
      <div v-if="book.completed" class="rating">
        <span
          v-for="star in 5"
          :key="star"
          @click="$emit('rate', star)"
        >
          {{ star <= book.rating ? '★' : '☆' }}
        </span>
      </div>

      <button
        @click="$emit('toggle-favorite')"
        :class="['btn', book.favorite ? 'btn-favorite-active' : 'btn-favorite']"
      >
        {{ book.favorite ? '❤️' : '🤍' }}
      </button>

      <button
        @click="$emit('toggle')"
        :class="['btn', book.completed ? 'btn-secondary' : 'btn-primary']"
      >
        {{ book.completed ? '✓ Прочитано' : 'Отметить прочитанной' }}
      </button>

      <button @click="$emit('delete')" class="btn btn-danger">✕</button>
    </div>
  </div>
</template>

<script setup>
defineProps(['book'])
defineEmits(['toggle', 'delete', 'rate', 'toggle-favorite'])
</script>

<style scoped>
.book-card {
  background: white;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.3s;
  border-left: 4px solid transparent;
}
.book-card.completed {
  background: #f0f7f0;
  opacity: 0.85;
  border-left-color: #4CAF50;
}
.book-card.favorite { border-left-color: #e91e63; }
.book-card.completed.favorite { border-left-color: #e91e63; }

.book-info { flex: 1; }
.book-title-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 4px;
}
.book-info h3 { color: #333; }
.favorite-badge {
  font-size: 0.75em;
  background: #fce4ec;
  color: #c2185b;
  padding: 2px 8px;
  border-radius: 12px;
}
.author { color: #666; font-size: 0.9em; margin-bottom: 4px; }
.genre {
  background: #e0e0e0;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.8em;
}
.book-actions { display: flex; gap: 8px; align-items: center; }
.rating { display: flex; gap: 2px; }
.rating span {
  font-size: 20px;
  cursor: pointer;
  color: gold;
  transition: transform 0.1s;
}
.rating span:hover { transform: scale(1.2); }
.btn {
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9em;
  transition: background 0.3s;
}
.btn-primary { background: #4CAF50; color: white; }
.btn-primary:hover { background: #45a049; }
.btn-secondary { background: #2196F3; color: white; }
.btn-secondary:hover { background: #1e87db; }
.btn-danger { background: #f44336; color: white; }
.btn-danger:hover { background: #da190b; }
.btn-favorite { background: #f8f8f8; border: 1px solid #ddd; font-size: 1.1em; }
.btn-favorite:hover { background: #fce4ec; }
.btn-favorite-active { background: #fce4ec; border: 1px solid #e91e63; font-size: 1.1em; }
</style>