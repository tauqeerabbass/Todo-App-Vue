<template>
  <h1 class="heading">Todo App</h1>
  <div class="container">
    <input type="text" @keyup.enter="addTodo" placeholder="Add your new todo" class="todo-input" v-model="newTask"/>
    <button class="todo-button" @click="addTodo">Add Task</button>

    <h2>Todo List</h2>
    <ul class="todo-list">
      <li v-for="(task, index) in todo" :key="index" :class="{ done: task.done }  ">
        {{ task.text }}
        <button class="delete-button" @click="deleteTodo(index)">Delete</button>
      </li>

    </ul>
  </div>
</template>

<script setup>

import {ref} from 'vue';

const todo = ref([]);
const newTask = ref('');

function addTodo() {
  const taskInput = newTask.value;

  if (taskInput.trim() !== ''){
    todo.value.push({text: taskInput.trim(), done: false});
    newTask.value = '';
  }

  newTask.value = '';
}

function deleteTodo(index) {
  todo.value.splice(index, 1);
}

</script>

<style scoped>
.container{
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 100px;
}
.heading {
  text-align: center;
  margin-bottom: 20px;
  font-weight: bold;
  font-size: 50px;
  margin-top: -250px;
}
.todo-input {
  padding: 10px;
  width: 400px;
  margin-right: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  margin-left: -300px;
}
.todo-button {
  padding: 10px 20px;
  background-color:teal;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
.todo-list{
  list-style-type: none;
  width: 800px;
  margin: 20px;
}
li{
  padding: 7px;
}
</style>
