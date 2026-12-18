<script setup>
import { reactive, ref, computed } from 'vue';

// Replace with your actual API Gateway Invoke URL + route
const API_URL = 'https://vqunf4jiyg.execute-api.us-west-2.amazonaws.com/subscribe';

const form = reactive({
    firstName: '',
    lastName: '',
    email: '',
    website: '' // Honeypot field for bots
});

const submitStatus = ref(null)
const submitMessage = ref(null)

const fallbackEmail = ref('');
const emailParts = ['justin', 'freesalsalibrary', 'com'];

const emailWarning = ref(false);
const isSubmitting = ref(false);
const submittingMessage = 'Submitting...';
const createdMessage = 'You were successfully subscribed. Please check your email for a confirmation.'
const updatedMessage = 'Your subscription was successfully updated. Please check your email for a confirmation.'
const errorMessage = 'Oops! Something went wrong. Please try again or contact us directly.'


const setSuccessTimeout = () => {
    setTimeout(() => {
        submitStatus.value = null;
    }, 5000);
}

const validateEmail = (email) => {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
};

const resetForm = () => {
    emailWarning.value = false;
    isSubmitting.value = false;
    form.firstName = '';
    form.lastName = '';
    form.email = '';
    form.website = '';
};

const handleSubmit = async () => {
  // 1. Silently stop if the hidden honeypot field was filled out by a bot
    if (form.website) {
        submitStatus.value = 'SUCCESS';
        return;
    }

    if (!validateEmail(form.email)) {
        emailWarning.value = true;
        return;
    }

    isSubmitting.value = true;
    submitStatus.value = 'SUBMITTING'

    try {
        // 2. Convert reactive object to application/x-www-form-urlencoded format
        const payload = new URLSearchParams({
            firstName: form.firstName,
            lastName: form.lastName,
            email: form.email
        });

    // 3. Send POST request to API Gateway
        const response = await fetch(API_URL, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/x-www-form-urlencoded'
            },
            body: payload.toString()
        });

        isSubmitting.value = false

        if (!response.ok) {
            console.error('Response NOT OK: ', response)
            throw new Error(`Response Not OK: Status: ${response.status}`);
        } else {
            let responseBody
            try {
                responseBody = await response.json();
            } catch(err) {
                console.error('Error Parsing Response Body', err)
                throw new Error('Error Parsing Response Body')
            }
            console.log('Response Body: ', responseBody);
            submitStatus.value = responseBody.status || 'ERROR'
            resetForm()
            setSuccessTimeout()
        }
    } catch(err) {
        console.error('Form Submission Error:', err);
        fallbackEmail.value = `${emailParts[0]}@${emailParts[1]}.${emailParts[2]}`;
        submitStatus.value = 'ERROR'
    } finally {}
};
</script>

<template>
    <div>
        <h3 id="calendar-header-title">Subscribe to the Weekly Events Newsletter</h3>
    </div>
    <form @submit.prevent="handleSubmit" class="contact-form">

        <div id="name-inputs">
            <div class="name-input-container">
                <label for="firstName">First Name</label>
                <input id="firstName" v-model.trim="form.firstName" type="text"/>
            </div>

            <div class="name-input-container">
                <label for="lastName">Last Name</label>
                <input id="lastName" v-model.trim="form.lastName" type="text"/>
            </div>    
        </div>

        <div>
        <label for="email"><span class="required">*</span> Email <span v-if="emailWarning" class="required">Please enter a valid email address.</span></label>
        <input id="email" v-model.trim="form.email" type="email" required />
        </div>

        <!-- Hidden honeypot input to catch spam bots -->
        <div class="honeypot" aria-hidden="true">
        <label for="website">Website</label>
        <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
        </div>

        <button type="submit" :disabled="isSubmitting">Submit</button>

        <p v-if="submitStatus === 'SUBMITTING'">{{ submittingMessage }}</p>
        <p v-if="submitStatus === 'CREATED'" class="success">{{ createdMessage }}</p>
        <p v-if="submitStatus === 'UPDATED'" class="success">{{ updatedMessage }}</p>
        <p v-if="submitStatus === 'ERROR'" class="error">
        {{ errorMessage }}
            <a :href="`mailto:${fallbackEmail}`">{{ fallbackEmail }}</a>
        </p>

  </form>
</template>

<style scoped>

h3 {
    text-align: center;
    font-family: Poppins;
    font-size: 2rem;
    color: #000;
    padding: 1rem;
}

.contact-form {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin: auto;
    width: 100%;
    max-width: 400px
}

.contact-form div {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
}

#name-inputs {
    display: flex;
    flex-direction: row;
    gap: 1rem;
}

#name-inputs > div {
  flex: 1;
  min-width: 0; /* Allows each column to shrink below default input width on mobile */
  display: flex;
  flex-direction: column;
  gap: 0.25rem; /* Optional: spacing between label and input */
}

input {
    padding: .5rem;
    border-radius: 4px;
}

.honeypot {
    position: absolute;
    left: -9999px;
    opacity: 0;
    pointer-events: none;
}

button {
    align-self: flex-start;
    padding: .5rem;
    background-color: #eeeeee;
    border: solid 2px #000000;
    border-radius: 4px;
    box-shadow: 0 0 0 #d175cb00;
    transition: 
        box-shadow 0.4s ease-in-out,
        transform 0.1s ease;
}

button:hover {
  box-shadow: 
    0 0 10px #d175cb,
    0 0 25px #d175cb;
}

button:active {
  transform: translateY(3px);
}


.required {
    color: #b91c1c;
}

.success {
    color: #15803d;
}

.error {
    color: #b91c1c;
}

@media (max-width: 767px) {

    h3 {
        font-size: 1.65rem;
    }

    p, a {
        font-size: 1rem;
        line-height: 1.5rem;
    }
}
</style>
