<script setup>
    import { onMounted, onUnmounted } from 'vue';

    const props = defineProps({
        handleCloseModal: Function
    })

    function onKeydown(e) {
        if (e.key === 'Escape') {
            props.handleCloseModal()
        }
    }

    onMounted(() => {
        document.addEventListener('keydown', onKeydown)
    })

    onUnmounted(() => {
        document.removeEventListener('keydown', onKeydown)
    })
 </script>

<!-- template is essentially our content -->
<template>
    <Teleport to="#portal">
        <div class="portal-container" role="dialog" aria-modal="true">
            <div role="button" tabindex="0" @click="props.handleCloseModal" class="portal-underlay"></div>
            <div class="portal-content">
                <slot/>
            </div>
        </div>
    </Teleport>
</template>

<!-- scoped attribute means any style is scope to this component alone
style to make our apps beautiful -->
<style scoped>
    .portal-container{
        position: fixed;
        top:0;
        left:0;
        width: 100vw;
        height:100vh;
        z-index:1001;
    }

    .portal-underlay{
        position: absolute;
        inset:0;
        background: var(--background-primary);
        opacity: 0.7;
        z-index: 999;
        border: none;
        padding: none;

    }

    .portal-content{
        position: absolute;
        z-index:1000;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        width: 600px;
        max-width: 90vw;
        max-height: 80vh;
        display: grid;
        place-items: center;
        background: var(--background-primary);
        border-radius: var(--border-radius-small);
        padding: 1rem;
        border: 1px solid var(--background-muted);
    }
</style>