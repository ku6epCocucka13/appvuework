<template>
  <div class="app">
    <header class="app-header">
      <h1>Список дел</h1>
      <p>Всего задач: {{ tasks.length }}</p>
    </header>
    
    <main class="tasks-container">
      <div class="tasks-list">
        <TaskItem 
          v-for="task in tasks" 
          :key="task.id" 
          :task="task"
        />
      </div>
    </main>
  </div>
</template>

<script>
import TaskItem from './components/TaskItem.vue'

export default {
  name: 'App',
  components: {
    TaskItem
  },
  data() {
    return {
      tasks: [
        {
          id: 1,
          title: 'Сходить в магазин',
          text: 'Нужно купить яйца и молоко'
        },
        {
          id: 2,
          title: 'Приготовить завтрак',
          text: 'Приготовить омлет и заварить кофе'
        },
        {
          id: 3,
          title: 'Отправиться на работу',
          text: 'Рабочий день начинается в 9:00'
        },
        {
          id: 4,
          title: 'Сходить на обед',
          text: 'Сегодня в бизнес ланче: борщ и макароны болоньезе'
        },
        {
          id: 5,
          title: 'Вернуться домой',
          text: 'Рабочий день заканчивается в 18:00'
        }
      ]
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f5f5f5;
  color: #333;
}

.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.app-header {
  text-align: center;
  margin-bottom: 30px;
  padding: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.app-header h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

.app-header p {
  font-size: 1.1rem;
  opacity: 0.9;
}

.tasks-container {
  background: white;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.tasks-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}
</style>