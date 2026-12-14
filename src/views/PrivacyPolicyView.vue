<script setup>
</script>

<template>
    <div class="return-home-link-container">
        <p class="return-home-link">
            <RouterLink to="/">Return To Home Page</RouterLink>
        </p>
    </div>
    <div id="privacy-policy-container">
        <div id="privacy-policy-header" class="privacy-policy-header">
            <h3>Privacy Policy for Free Salsa Library</h3>
            <p>Effective Date: December 14, 2026</p>
            <p>Free Salsa Library ("we," "us," or "our") operates a community messaging service and 
                application via WhatsApp for salsa dancers in Portland, Oregon. This Privacy Policy 
                explains how we collect, use, share, and protect your information when you interact 
                with our WhatsApp Business account and community features.
            </p>
        </div>
        <div id="privacy-policy-section-1" class="privacy-policy-section">
            <h4>1. Information We Collect</h4>
            <p>
            When you interact with Free Salsa Library on WhatsApp, we may collect:
                <ul>
                    <li>Contact & Profile Information: Your phone number, WhatsApp display name, and any name you choose to provide during signups or submissions.</li>
                    <li>Event & Community Data: Your RSVPs and registration details for salsa classes, workshops, and practicas, as well as your notification preferences.</li>
                    <li>User Submissions: Spotify song links and related details you submit through our "Salsa Song of the Day" WhatsApp Flow, including your selection on whether to credit your name.</li>
                    <li>Message Content: Messages, commands, and replies you send to our WhatsApp number.</li>
                </ul>
            </p>
        </div>
        <div id="privacy-policy-section-2" class="privacy-policy-section">
            <h4>2. How We Use Your Information</h4>
            <p>We use the information we collect strictly to operate and improve our community services, including to:
                <ul>
                    <li>Onboard you into the Free Salsa Library community.</li>
                    <li>Manage signups, attendance, and logistics for classes, workshops, and practicas.</li>
                    <li>Send you class invites, schedule updates, and event notifications that you have explicitly opted in to receive.</li>
                    <li>Review and share song submissions for our "Salsa Song of the Day" feature.</li>
                    <li>Respond to your questions and community support requests.</li>
                </ul>
            </p>
        </div>
        <div id="privacy-policy-section-3" class="privacy-policy-section">
            <h4>3. Community Sharing ("Salsa Song of the Day")</h4>
            <p>When you submit a Spotify link through our WhatsApp Flow, you are given a checkbox option to allow us to share your name alongside your submission:
                <ul>
                    <li>If you check the box: We may share the Spotify link and your name with the broader Free Salsa Library WhatsApp community group.</li>
                    <li>If you leave the box unchecked: Your Spotify link will be shared anonymously without your name or phone number attached.</li>
                </ul>
            </p>
        </div>
        <div id="privacy-policy-section-4" class="privacy-policy-section">
            <h4>4. How We Share Information with Third Parties</h4>
            <p>We do not sell, rent, or trade your personal information. We only share data as necessary to run the service:
                <ul>
                    <li>WhatsApp / Meta: Our messaging service runs on the WhatsApp Business Platform. Your messages and metadata are processed by Meta in accordance with the WhatsApp Business Terms of Service and Privacy Policy.</li>
                    <li>Service Providers: We may use secure third-party tools (such as cloud hosting, databases, or workflow automation tools) to store RSVPs and run our WhatsApp Flows. These providers only access your data to perform services on our behalf.</li>
                    <li>Spotify Links: Submitting or opening Spotify links is subject to Spotify's own Privacy Policy.</li>
                    <li>Legal Compliance: We may disclose information if required to do so by law or to protect the safety and rights of our community members.</li>
                </ul>
            </p>
        </div>
        <div id="privacy-policy-section-5" class="privacy-policy-section">
            <h4>5. Your Choices, Opt-Out, and Data Deletion</h4>
            <p>
                <ul>
                    <li>Notification Preferences: You only receive class invites and event notifications if you request or opt in to them.</li>
                    <li>Opting Out: You can stop receiving notifications or leave the community at any time by replying "STOP" in our WhatsApp chat or by contacting us directly.</li>
                    <li>Access & Deletion: You may request a copy of the personal data we hold about you or ask us to delete your information from our records at any time by emailing justin@freesalsalibrary.com.</li>
                </ul>
            </p>
        </div>
        <div id="privacy-policy-section-6" class="privacy-policy-section">
            <h4>6. Data Retention and Security</h4>
            <p>We keep your contact details, RSVP history, and notification preferences only 
                for as long as you remain an active participant in the Free Salsa Library community, 
                or as needed to manage upcoming events. We use reasonable administrative and technical 
                safeguards—such as restricted admin access and encrypted platforms—to protect your 
                information against unauthorized access or disclosure.
            </p>
        </div>
        <div id="privacy-policy-section-7" class="privacy-policy-section">
            <h4>7. Children's Privacy</h4>
            <p>
                Free Salsa Library is intended for adults and individuals aged 16 and older. 
                We do not knowingly collect personal information from children under 13. 
                If you believe a child under 13 has provided us with personal data, 
                please contact us so we can delete it.
            </p>
        </div>
        <div id="privacy-policy-section-8" class="privacy-policy-section">
            <h4>8. Changes to This Policy</h4>
            <p>
                We may update this Privacy Policy from time to time as we add new community 
                features (such as event ticketing or payment processing). When we make changes,
                we will update the "Effective Date" at the top of this page.
            </p>
        </div>
        <div id="privacy-policy-section-8" class="privacy-policy-section">
            <h4>9. Contact Us</h4>
            <p>
                If you have any questions about this Privacy Policy or your personal data, please contact Justin at:
                <ul>
                    <li>Email: justin@freesalsalibrary.com</li>
                    <li>Community: Free Salsa Library (Portland, Oregon)</li>
                </ul>
            </p>
        </div>
    </div>
    <div class="return-home-link-container">
        <p class="return-home-link">
            <RouterLink to="/">Return To Home Page</RouterLink>
        </p>
    </div>
</template>

<style scoped>

#privacy-policy-container {
    padding: 1rem;
}

h3 {
    padding: .75rem 0;
}

h4 {
    font-family: Poppins;
    padding: .75rem 0;
    font-size: 1.25rem;
}

p {
    padding: .5rem 0;
    font-size: 1rem;
}

p > a {
    text-decoration: none;
    font-weight: bold;
    font-size: 1.25rem;
    color: #d175cb;
}

ul {
    padding: .5rem;
    list-style-type: disc;
    list-style-position: inside;
}

li {
    font-size: 1rem;
    font-family: Inter;
}



@media (max-width: 767px) {
  #home-view-container {
    padding: 0.5rem;
  }
}

</style>