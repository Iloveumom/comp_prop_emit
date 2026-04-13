<template>
  
  <div class="p-4 border rounded shadow bg-white w-64">
    <h2 class="text-xl font-bold text-blue-600">
      {{ name }}
    </h2>

    <p class="text-gray-600">
      {{ role }}
    </p>
    <button class="mt-3 bg-blue-500 text-white px-3 py-1 rounded">
      View Profile
    </button>
        <button @click="deleteProfile" class="mt-3 bg-red-500 text-white px-3 py-1 rounded">Delete profile</button>

  </div>
 
</template>
<script setup>
    const props=defineProps(['name','role','id']);


    const emit=defineEmits(["deleteUserEvent"]);
    function deleteProfile()
    {
        emit("deleteUserEvent");
    }
</script>