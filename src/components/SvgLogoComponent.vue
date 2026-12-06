<script setup>
const logoPaths = [
  'm 8.56865,2.96363 c -2.51360,1.85721 -5.23116,-4.14260 -7.45895,-1.99105 -2.22779,2.15155 2.22778,7.66588 4.09497,5.47222',
  'm 2.72807,4.49021 c 2.51358,-1.85721 5.23114,4.14260 7.45893,1.99105 2.22779,-2.15155 -2.22777,-7.66588 -4.09497,-5.47222'
]
</script>

<template>
    <div class="svg-logo-container">
        <svg viewBox="0 0 11.2967 7.4538" stroke-width="1" stroke-linecap="round" class="logo-svg">
<!-- First half -->
            <g class="logo-group">
                <path
                    v-for="(d, index) in logoPaths"
                    :key="index"
                    :d="d"
                    class="logo-path"
                />
            </g>
        </svg>
    </div>
</template>

<style scoped>

.svg-logo-container {
    width: 150px;
    display: flex;
    align-items: center;
    margin: 0 auto;
    justify-content: center;
}

svg {
    overflow: visible;
}

.logo-group {
  animation: pulseGlow 4s cubic-bezier(0.15, 0.85, 0.35, 1) infinite;
  --shadow-base-color: #fff;
  --shadow-color: #d175cb;
  --shadow-width-small: .25px;
  --shadow-width-big: .4px;
}

.logo-path {
  fill: none;
  stroke: #d175cb;
  stroke-width: 1;
  stroke-linecap: round;
  stroke-linejoin: round;
  transition: filter 0.3s ease;
}

@keyframes pulseGlow {

    0%, 12.49%, 24.99%, 49.99%, 68.74%, 87.49% {
        filter: drop-shadow(0 0 0.01px transparent) 
                drop-shadow(0 0 0.01px transparent);
        animation-timing-function: cubic-bezier(0.16, 1, 0.3, 1);
    }

    14.5%, 27%  {
        filter: drop-shadow(0 0 .25px var(--shadow-base-color)) 
                drop-shadow(0 0 var(--shadow-width-small) var(--shadow-color));
        animation-timing-function: cubic-bezier(0.4, 0, 0.7, 1);
    }

    52%, 70.75%, 89.5%  {
        filter: drop-shadow(0 0 .25px var(--shadow-base-color)) 
                drop-shadow(0 0 var(--shadow-width-big) var(--shadow-color));
        animation-timing-function: cubic-bezier(0.4, 0, 0.7, 1);
    }
}

@media (max-width: 600px) {
    .svg-logo-container {
        width: 80px;
    }

    .svg-logo-container {
        padding: .5rem;
    }
}

</style>