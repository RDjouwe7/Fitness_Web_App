<!-- All our logic and interactivity is going to go inside -->
<script setup>
import Layout from './components/layouts/Layout.vue';
import Dashboard from './components/pages/Dashboard.vue';
import Welcome from './components/pages/Welcome.vue';
import Workout from './components/pages/Workout.vue';
import {computed, onMounted, ref } from 'vue';
import { workoutProgram } from './utils';

const defaultData = {}
for (let workoutIdx in workoutProgram){
  const workoutData = workoutProgram[workoutIdx]
  defaultData[workoutIdx]= {} // initialize the workout data obj

  //nested loop to loop over every exercise within workout, and initialize its input value to an empty string

  if (!Array.isArray(workoutData.workout)) continue;
  for (let e of workoutData.workout){
    defaultData[workoutIdx][e.name] =''
  }
}
const selectedDisplay = ref (1)
const data = ref(defaultData) //stateful variable {1....30 : {exercise_name: '',  ....}}
const selectedWorkout = ref (-1)

const isWorkoutComplete = computed(() => {
  const currWorkout = data.value?.[selectedWorkout.value]
  if (!currWorkout) {return false} //guard clause to exit function

  const isCompleteCheck = Object.values(currWorkout).every(ex => !!ex)
  return isCompleteCheck
})


const firstIncompleteWorkoutIndex = computed( () => {
  const allWorkouts = data.value
  if (!allWorkouts) { return -1 }

  //loop over every key value pair and check if the workout is complete or not
for (const [index, workout] of Object.entries(allWorkouts)){
  const isComplete = Object.values(workout).every(ex => !!ex)
  if(!isComplete){
    return parseInt(index)
  }
}
return -1
})


function handleChangeDisplay(idx) {
  selectedDisplay.value = idx
}

function handleSelectWorkout(idx) {
  selectedDisplay.value = 3
  selectedWorkout.value = idx
}

function handleSaveWorkout() {
  //To save the current data to localstorage so that we can retrieve it next time

  localStorage.setItem('workoutsMina', JSON.stringify(data.value))

  //Show the Dashboard
  selectedDisplay.value = 2

  //deselect a workout
  selectedWorkout.value = -1
}

function handleResetPlan() {
  selectedDisplay.value = 1
  selectedWorkout.value= -1
  data.value = defaultData
  localStorage.removeItem('workoutsMina')
}

onMounted(() => {
  if(!localStorage) {return}
  if(localStorage.getItem('workoutsMina')){
    const savedData = JSON.parse(localStorage.getItem('workoutsMina'))
    data.value = savedData
    selectedDisplay.value = 2 //If they have data they don't have to land on the welcome screen
  }
})
 </script>

<template>
  <Layout>
    <!-- PAGE 1 -->
    <Welcome :handleChangeDisplay="handleChangeDisplay"  v-if="selectedDisplay == 1"/>
    <!-- PAGE 2 -->
    <Dashboard :handleResetPlan="handleResetPlan" :firstIncompleteWorkoutIndex="firstIncompleteWorkoutIndex" :handleSelectWorkout ="handleSelectWorkout" v-if="selectedDisplay == 2"/>
    <!-- PAGE 3 -->
    <Workout :handleSaveWorkout="handleSaveWorkout" :isWorkoutComplete="isWorkoutComplete" :data="data" :selectedWorkout="selectedWorkout" v-if="workoutProgram?.[selectedWorkout]"/>
  </Layout>
</template>

<!-- scoped attribute means any style is scope to this component alone
style to make our apps beautiful -->
<style scoped>

</style>