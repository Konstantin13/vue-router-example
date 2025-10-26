<script setup></script>

<template>
    <div>
        <router-link to="/">Главная</router-link>
        <router-link to="/about">О нас</router-link>

        <router-link :to="`/user/43`">Профиль</router-link>

        <router-link :to="{ name: 'user', params: { id: 42 } }">Профиль</router-link>
    </div>

    <router-view />
</template>

<style scoped></style>
