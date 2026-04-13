<script setup>
import {ref} from 'vue'
import UserCard from './components/card.vue'
const users=ref([ 
  { id:"1",name: "Aman", role: "Frontend Developer" },
  {id:"2", name: "Rahul", role: "Backend Developer" },
  {id:"3", name: "Neha", role: "UI Designer" },
  {id:"4", name: "Neha", role: "UI Designer" },
  {id:"5", name: "Neha", role: "UI Designer" }
  ]);
  function removeUser(id)
  {

    users.value.splice(
    users.value.findIndex(u => u.id === id),
    1
  )
  }
</script>

<template>
  <div class="container mx-auto p-4">
<div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">

          <UserCard 
            v-for="(user,i) in users" 
            :key="user.id"
            :id="user.id"
            :name="user.name"
            :role="user.role"
            
            @deleteUserEvent="removeUser"
          />
</div>
</div>
</template>

<style scoped></style>
