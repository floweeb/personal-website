<script setup lang="ts">
    defineProps<{
        msg: string;
    }>();
</script>

<template>
    <div><h1> {{ msg }}</h1></div>
    
    <div><h2> Trying to close an issue automatically </h2></div>
</template>