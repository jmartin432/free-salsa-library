<template>
    <footer>   
        <div id="footer-message">
            <span class="footer-emoji">💃</span><span id="footer-tag-text">&nbsp;&nbsp;Never Miss a Chance to Dance!&nbsp;&nbsp;</span><span class="footer-emoji">🕺</span><br>
            <span id="footer-copyright-text">&#169; {{ copyrightYear }} - Free Salsa Library</span><br>
            <span><RouterLink to="/privacy-policy">Privacy Policy</RouterLink></span><br>
        </div>        
    </footer>
</template>

<script>
    export default {
        data() {
            return {
                copyrightYear: new Date().getFullYear()
            };
        },
    }
</script>

<style scoped>

footer {
    display: flex;
    width: 100%;
    justify-content: center;
    padding: 2rem 0;
    margin-top: 1rem;
    border-top: 1px solid #000;
}

#footer-message {
    text-align: center;
    font-size: 1rem;
}

.footer-emoji {
    display: inline-block;
    font-size: 2rem;
    transition-duration: .75s;
}

footer:hover .footer-emoji {
    transform: scale(-1, 1);
}

span {
    display: inline-block;
    padding: .25rem
}

span > a {
    font-size: 1rem;
}

@media (max-width: 600px) {
  p {
    font-size: 1rem;
  }

  .footer-emoji {
    font-size: 1rem;
  }
}
</style>