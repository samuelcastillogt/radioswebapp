<script setup lang="ts">
import ButtonLink from './ui/ButtonLink.vue';

</script>

<template>
    <section class="sidebar">
        <input type="text" placeholder="Buscar estaciones..." />
        <h2>Categorias</h2>
        <ul>
            <li>Rock</li>
            <li>Variedad</li>
            <li>Religiosas</li>
            <li>Deportes</li>
        </ul>
        <ButtonLink text="Descargar App" link="https://play.google.com/store/apps/details?id=com.samuelcastillo.radiosFree"/>
    </section>
</template>