<script setup> 
    import { workoutProgram } from '../utils';
    const workoutTypes = ['Push', 'Pull', 'Legs', 'Runs', 'Rest']
    defineProps({
        handleSelectWorkout: Function,
        firstIncompleteWorkoutIndex: Number,
        handleResetPlan: Function
    })
</script>

<!-- template is essentially our content -->
<template>
    <section id="grid">
        <button :disabled="workoutIdx > 0 && workoutIdx > firstIncompleteWorkoutIndex" @click="()=> handleSelectWorkout((workoutIdx))" :key ="workoutIdx" v-for="(workout, workoutIdx) in Object.keys(workoutProgram)" class="card-button plan-card">
            {{console.log(firstIncompleteWorkoutIndex) }}
            <div>
                <p>Day {{ workoutIdx < 9 ? '0' + (workoutIdx + 1) : workoutIdx + 1 }}</p>
                <i class="fa-solid fa-dumbbell" v-if="workoutIdx % 5 == 0"></i>
                <i class="fa-solid fa-weight-hanging" v-if="workoutIdx % 5 == 1"></i>
                <i class="fa-solid fa-fire"v-if="workoutIdx % 5 == 2"></i>
                <i class="fa-solid fa-person-running" v-if="workoutIdx % 5 == 3"></i>
                <i class="fa-solid fa-bolt" v-if="workoutIdx % 5 == 4"></i>
            </div>
            <h3>{{ workoutTypes[workoutIdx % 5] }}</h3>
        </button>
        <button :disabled="firstIncompleteWorkoutIndex != -1" @click="handleResetPlan" class="card-button plan-card-reset">
            <p>Reset</p>
            <i class="fa-solid fa-rotate-left"></i>
        </button>
    </section>

</template>

<!-- scoped attribute means any style is scope to this component alone
style to make our apps beautiful -->
<style scoped>
    #grid {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr ));
    }
    #grid button{
        width:100%;
    }

    #grid button:disabled{
        box-shadow: none;
        cursor: not-allowed;
    }

    .plan-card{
        display: flex;
        flex-direction: column;
    }

    .plan-card-reset{
        display: flex;
        align-items:center;
        justify-content: center;
        gap: 1rem;
    }

    .plan-card div{
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 0.5rem;
    }

    .plan-card div p{
        text-align: left;
    }

    @media(min-width: 640px){
        #grid{
            grid-template-columns: repeat(4, minmax(0, 1fr));
        }
    }
</style>