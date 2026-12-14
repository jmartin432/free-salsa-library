<script setup>
import PngLogoComponent from './PngLogoComponent.vue';
import SvgLogoComponent from './SvgLogoComponent.vue'

</script>

<template>
    <header>
        <RouterLink to="/" class="header-container" aria-label="Home">
    
            <div class="header-image-container">
                <SvgLogoComponent />
                <!-- <PngLogoComponent /> -->
            </div>
            <div class="header-text-container">
                <h1>Free Salsa Library</h1>
                <h2>Dance! Dance! Dance!</h2>
            </div>
        </RouterLink>
            <!-- <nav>
                <RouterLink to="/">Content</RouterLink>
                <RouterLink to="/about">About</RouterLink>
                <RouterLink to="/contact">Contact</RouterLink>
            </nav> -->
    </header>
</template>

<style scoped>

header {
    display: flex;
    gap: 1rem;
    max-height: 100vh;
    width: 100%;
    margin-bottom: 1rem;
    border-bottom: 1px solid #000;
}

.header-container {
    /* width: 100%; */
    gap: 1rem;
    display: inline-flex;
    align-items: center;
    margin: 0 auto;
    justify-content: center;
    margin-bottom: 1rem;
    text-decoration: none;
}

.header-image-container {
    padding: 1rem;
}

img {
    width: 125px;
}

h1 {
    font-size: 4rem;
    color: #000;
    font-family: Oswald;
    font-weight: 700;
    /* text-shadow: 2px 2px 5px #D175CB88; */
    margin: 0;
}

h2 {
    font-size: 3rem;
    color: #000;
    font-family: Poppins;
    font-weight: 400;
    margin: 0;
}

@media (max-width: 600px) {
    .header-container {
        flex-direction: column;
        gap: 0;
    }

    .header-image-container {
        padding: .5rem;
    }

    .header-text-container {
        text-align: center;
    }

    img {
        width: 70px
    }

    h1 {
        font-size: 2rem;
    }

    h2 {
        font-size: 1.5rem;
    }
}

/* nav a {
    color: #000;
    text-decoration: none;
    display: inline-block;
    padding: 0 1rem;
    border-left: 1px solid #000;
    font-family: "Open Sans";
    font-weight: 500;
} */

/* nav a:hover {
    background-color: #555;
}

nav a.router-link-exact-active {
    color: #000;
    cursor: default;
    text-decoration: none;
}

nav a.router-link-exact-active:hover {
    background-color: transparent;
}

nav a:first-of-type {
    border: 0;
} */

</style>