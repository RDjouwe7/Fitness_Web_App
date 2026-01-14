<script setup> 
    import { gymHealthFacts } from '../../utils';
import Grid from '../Grid.vue';
    
    //Random Number betwween 0 and array length - 1
    const randomNumber = Math.floor(Math.random() * gymHealthFacts.length)
    const todaysfact = gymHealthFacts[randomNumber]

    const props =defineProps({
        handleSelectWorkout: Function,
        firstIncompleteWorkoutIndex: Number
    })
</script>

<!-- template is essentially our content -->
<template>
<section id="dashboard">
    <div class="card tip-container">
        <h2> Welcome Mina </h2>
        <div>
            <p class ="tip"> <strong> Daily Tip </strong> <br/> {{todaysfact }}</p>
        </div>
        <button @click="()=> handleSelectWorkout(firstIncompleteWorkoutIndex < 0 ? 0: firstIncompleteWorkoutIndex)"> Start workout  &rarr;</button>
    </div>
    <Grid v-bind="props"/>
</section>
</template>

<!-- scoped attribute means any style is scope to this component alone
style to make our apps beautiful -->
<style scoped>
    .tip-container,
    .tip-container div,
    #dashboard {
        display:flex;
    }

    .tip-container,
    #dashboard {
        flex-direction: column;
    }

    #dashboard {
        gap: 2rem;
    }

    .tip-container{
        gap: 0.5rem;
    }

    @media (min-width: 640px){
        .tip-container{
            gap: 1rem
        }
    }
</style>