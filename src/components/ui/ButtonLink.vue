<script setup lang="ts">
defineProps<{text: string, link: string}>()
</script>

<template>
    <a :href="link" target="_blank" rel="noopener noreferrer" class="a-hidden">
        <div class="btn primary">
            <p>{{ text }}</p>
        </div>
    </a>
</template>