<script setup> 
    defineProps({
        handleChangeDisplay: Function
    })
</script>

<!-- template is essentially our content -->
<template>
    <section id = "welcome">
        <div class ="benefits" >
            <h2>Here is your complete Workout Program  <br/> You got this mama😁</h2>
            <div>
                <p> Every rep you finish is a love letter to your future self and I'm so proud of you ❤️💪✨ </p>
                <p>God gave you this strength for a reason! Honor it today, one workout at a time 🙏🏽🔥</p>
                <p>You're not just training your body, mama! you're growing in discipline, confidence, and grace 🌸🏋️‍♀️</p>
            </div>
        </div>
        <div>
            <h3>The training Plan</h3>
            <p>This training plan follows a structure known as
            <strong>Mina's Strength Journey</strong>
            </p>
            <h5><i>Push &rarr; Pull &rarr; Legs &rarr; Cardio &rarr; Rest &rarr;Repeat</i></h5>
        </div>
        <div class ="card challenge">
            <h3> Your challenge </h3>
            <p> Complete all the workouts and track your progress along the way </p>
            <p> Good Luck 🥲 </p>
            <button @click="() => handleChangeDisplay(2)"> Start &rarr;</button>
        </div>
    </section>
<!-- <div>
<h1 class="text-gradient"> Welcome to your Fitness Program </h1>
</div> -->
</template>

<!-- scoped attribute means any style is scope to this component alone
style to make our apps beautiful -->
<style scoped>
    #welcome, 
    .challenge,
    .benefits{
        display: flex;
        flex-direction: column;
    }

    #welcome {
        gap: 1.5rem;
    }
    .benefits{
        gap: 0.5rem; 
    }

    @media (min-width: 640px){
        #welcome{
            gap: 2 rem; 
            padding: 1rem 0;
        }

        .benefits {
            gap:1 rem
        }
    }
</style>