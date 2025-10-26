<template>
    <div>
        User {{userId}}
    </div>
</template>

<script setup>

import { useRoute } from 'vue-router';
import { computed } from 'vue';

const route = useRoute()

const userId = computed(() => {
    return route.params.id;
});

</script>

<style lang="scss" scoped>

</style>