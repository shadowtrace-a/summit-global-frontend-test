<template>
    <div class="main-wrapper">
        <AppHeader />
        <AppSection1 />
        <AppSection2 />
        <AppEtc />
    </div>
</template>

<script>
import AppHeader from '@/components/header.vue'
import AppSection1 from '@/components/section-1.vue'
import AppSection2 from '@/components/section-2.vue'
import AppEtc from '@/components/etc.vue'

export default {
    name: 'AppIndex',
    components: {
        AppHeader,
        AppSection1,
        AppSection2,
        AppEtc
    }
}
</script>