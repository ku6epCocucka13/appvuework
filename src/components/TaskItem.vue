<template>
  <div class="task-item">
    <div class="task-header">
      <h3 class="task-title">{{ task.title }}</h3>
      <span class="task-id">#{{ task.id }}</span>
    </div>
    <div class="task-content">
      <p class="task-text">{{ task.text }}</p>
    </div>
    <div class="task-footer">
      <span class="task-status">В процессе</span>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TaskItem',
  props: {
    task: {
      type: Object,
      required: true,
      validator(value) {
        return value.id && value.title && value.text
      }
    }
  }
}
</script>

<style scoped>
.task-item {
  background: #fff;
  border: 1px solid #e1e1e1;
  border-radius: 8px;
  padding: 20px;
  transition: all 0.3s ease;
  cursor: pointer;
  position: relative;
  overflow: hidden;
}

.task-item::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 4px;
  height: 100%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.task-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  border-color: #667eea;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 10px;
}

.task-title {
  color: #2c3e50;
  font-size: 1.3rem;
  font-weight: 600;
  margin: 0;
  flex: 1;
}

.task-id {
  background: #667eea;
  color: white;
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: 500;
}

.task-content {
  margin-bottom: 15px;
}

.task-text {
  color: #555;
  line-height: 1.5;
  margin: 0;
  font-size: 1rem;
}

.task-footer {
  display: flex;
  justify-content: flex-end;
}

.task-status {
  background: #e3f2fd;
  color: #1976d2;
  padding: 4px 12px;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: 500;
}

/* Адаптивность */
@media (max-width: 600px) {
  .task-header {
    flex-direction: column;
    gap: 8px;
  }
  
  .task-id {
    align-self: flex-start;
  }
}
</style>