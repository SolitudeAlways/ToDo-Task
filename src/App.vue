<script setup>

import {computed, reactive } from 'vue';

const todos = reactive([
  {id: 1, text: 'Основы реактивности', completed: false},
  {id: 2, text: 'Синтаксис (интерполяция, bind-атрибутов)', completed: false},
  {id: 3, text: 'Вычисляемые свойства. Метод computed()', completed: false},
  {id: 4, text: 'Вывод списков (деректива v-for, списки объектов, ключи)', completed: false},
  {id: 5, text: 'Динамическое управление классами и стилями с помощью v-bind', completed: false},
  {id: 6, text: 'Базовая обработка событий', completed: false},
  {id: 7, text: 'Динамическое управление классами и стилями с помощью v-bind', completed: false},
  {id: 8, text: 'Условный рендеринг (директивы v-if и v-show)', completed: false},
  {id: 9, text: 'Упрощенный жизненный цикл', completed: false}
])

function clearAll() {
  todos.length = 0
}

function changeCompletedValue (todo){
  todo.completed = true
}


function removeTodo(id) {
  const index = todos.findIndex(todo => todo.id === id)

  if (index !== -1) {
    todos.splice(index, 1)
  }
}

function clearCompleted() {
  for (let i = todos.length -1; i >= 0; i--) {
    if (todos[i].completed) todos.splice(i, 1)
  }
}

const taskCounter = computed(() => todos.length)
</script>

<template>
 <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="stylesheet" href="style.css" />
    <title>Todo List</title>
  </head>
    <div class="container todo-app">
      <h1 class="title">Todo List</h1>

      <div class="todo-app__main">
        <ul class="todo-list">
          <li v-for="todo in todos" :key="todo.id" class="todo-list__item" :class="{'todo-list__item--completed' : todo.completed}">
            <span class="todo-list__item-text">{{ todo.text }}</span>
            <button @click="changeCompletedValue(todo)" :disabled="todo.completed" class="btn btn--check" aria-label="Завершить">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512" width="15" height="22">
                <path
                  d="M438.6 109.4c-12.5-12.5-32.8-12.5-45.3 0L160 320.7l-92.3-92.3c-12.5-12.5-32.8-12.5-45.3 0s-12.5 32.8 0 45.3l112 112c12.5 12.5 32.8 12.5 45.3 0l288-288c12.6-12.5 12.6-32.8 .1-45.3z"
                />
              </svg>
            </button>
            <button @click="removeTodo(todo.id)" class="btn btn--delete" aria-label="Удалить">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512" width="15" height="22">
                <path
                  d="M135.2 17.7L128 32 32 32C14.3 32 0 46.3 0 64S14.3 96 32 96l384 0c17.7 0 32-14.3 32-32s-14.3-32-32-32l-96 0-7.2-14.3C307.4 6.8 296.3 0 284.2 0L163.8 0c-12.1 0-23.2 6.8-28.6 17.7zM416 128L32 128 53.2 467c1.6 25.3 22.6 45 47.9 45l245.8 0c25.3 0 46.3-19.7 47.9-45L416 128z"
                />
              </svg>
            </button>
          </li>
        </ul>
        <div v-if="!todos.length" class="todo-list__empty">
          <p>Список задач пуст</p>
        </div>
      </div>

      <div v-if="todos.length > 0" class="todo-app__footer">
        <p class="todo-app__footer-text">Заданий осталось: {{ taskCounter }}</p>
        <button @click="clearCompleted" class="btn btn--clear">Удалить завершенные</button>
        <button @click="clearAll" class="btn btn--clear">Очистить список</button>
      </div>
    </div>
</template>

<style src="./App.css"></style>
