<script setup> </script>

<!-- template is essentially our content -->
<template>
<header> 
    <h1 class ="text-gradient"> Mina's Strength Journey</h1>
</header>
<main>
    <slot/>
</main>
<footer> 
    <small>Created by your ❤️‍🔥 Fav Person RD7 ❤️‍🔥</small>
    <a href="https://www.linkedin.com/in/rdjouwe" target ="_blank">
    <img alt="profile picture" src="https://media.licdn.com/dms/image/v2/D4D03AQFzfmwNTU0LKg/profile-displayphoto-scale_200_200/B4DZrLHS9_JEAY-/0/1764344292482?e=1769644800&v=beta&t=udJl_f3zr0g8kgtwfnLivT6SLIIwFTLnU-JsdKY4aoU"/>
    <p>Rick Djouwe</p>
    <i class="fa-brands fa-linkedin"></i>
    </a>
</footer>
</template>

<!-- scoped attribute means any style is scope to this component alone
style to make our apps beautiful -->
<style scoped>
    header, footer , main{
        padding: 1rem;
        width: 100%;
        max-width: 600px;
        margin: 0 auto;
    }

    main{
        flex: 1; /* Getting as much space as possible */
    }
    footer{
        display: flex;
        flex-direction: column;
        gap: 0.5 rem; 
        align-items: center;
        padding: 2 rem 0;
        padding: 3 rem;
    }

    footer a{
        display: flex;
        align-items: center;
        gap: 0.5rem;
        padding: 0.3rem;
        padding-right:0.5rem;
        background: var(--background-muted); 
        border-radius: 4rem;
        border: 1px solid transparent; 
        transition-duration: 200ms;
        text-decoration: none;
    }

    footer a:hover{
        border-color: var(--color-link);
    }
    footer a img {
        max-width: 30px;
        aspect-ratio: 1/1;
        border-radius: 100%;
    }

</style>