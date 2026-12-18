<script setup>
import { computed } from 'vue';
import SubscribeFormContainer from './SubscribeFormContainer.vue';

const calendarUrl = "https://calendar.google.com/calendar/u/0?cid=Y180YjQ5YjIzYzU3YmE5ZmJmOTIxNmEyMmJjZTM5ZDM2ODdmOTlmMzI5ZmMxYzhlNzQ3ZTFiNWQ1OWY2ZGE4YmY0QGdyb3VwLmNhbGVuZGFyLmdvb2dsZS5jb20";

const calendarIds = {
    socials: {
        src: 'c_4b49b23c57ba9fbf9216a22bce39d3687f99f329fc1c8e747e1b5d59f6da8bf4@group.calendar.google.com',
        color: '#d175cb'
    },
    liveMusic: {
        src: 'c_3ecc14b269cfad65426faccd5af51573d5091c3561c15ecafb61f4ade87b8884@group.calendar.google.com', 
        color: '#75c6d1'
    },
    workshops: {
        src: 'c_5092643965fd43cece1b423ef2a785e0bd8766e60a84943b682858f063102987@group.calendar.google.com',
        color: '#77d175'
    },
    congresses: {
        src: 'c_4121713180e88bd87154139d8601c9412590fb7ea27e603ca3b6763b1b404d11@group.calendar.google.com',
        color: '#8675d1'
    }
}

const eventFormUrl = "https://airtable.com/app9LkiiJl1SaYYnt/pagKc5as9NU85TaHJ/form"

const calendarId = 'Y180YjQ5YjIzYzU3YmE5ZmJmOTIxNmEyMmJjZTM5ZDM2ODdmOTlmMzI5ZmMxYzhlNzQ3ZTFiNWQ1OWY2ZGE4YmY0QGdyb3VwLmNhbGVuZGFyLmdvb2dsZS5jb20';

const desktopCalendarUrl = computed(() => {

    const sources =  Object.values(calendarIds)
        .map( cal => `src=${encodeURIComponent(cal.src)}&color=${encodeURIComponent(cal.color)}`)
        .join('&')
    
    const height = 600;
    const wkst = 1;
    const ctz = 'America%2FLos_Angeles'
    const mode = 'MONTH'
    const showTitle = 1; //Removes the long calendar title
    const showTabs = 1; //Hides the Month/Week/Agenda switcher)
    const showPrint = 1; //Hide print icon
    const showCalendars = 0; //Hides the calendar dropdown
    const showTz = 0; //hides timezone

    const base = `https://calendar.google.com/calendar/embed?${sources}`
    const otherParams = `&mode=${mode}&height=${height}&wkst=${wkst}&ctz=${ctz}`
    const showParams = `&showTitle=${showTitle}&showTabs=${showTabs}&showPrint=${showPrint}&showCalendars=${showCalendars}&showTz=${showTz}`

    return `${base}${showParams}${otherParams}`

})

const mobileCalendarUrl = computed(() => {

    const sources =  Object.values(calendarIds)
        .map( cal => `src=${encodeURIComponent(cal.src)}&color=${encodeURIComponent(cal.color)}`)
        .join('&')
        
    const wkst = 1;
    const ctz = 'America%2FLos_Angeles'
    const mode = 'AGENDA'
    const showTitle = 0;
    const showTabs = 1;
    const showPrint = 0;
    const showCalendars = 0;
    const showTz = 0;

    const base = `https://calendar.google.com/calendar/embed?${sources}`
    const otherParams = `&mode=${mode}&wkst=${wkst}&ctz=${ctz}`
    const showParams = `&showTitle=${showTitle}&showTabs=${showTabs}&showPrint=${showPrint}&showCalendars=${showCalendars}&showTz=${showTz}`

    return `${base}${showParams}${otherParams}`
})

</script>

<template>
    <div id="calendar-container">
        <h3 id="calendar-header-title">Portland Salsa Events Calendar</h3>

        <div id="calendar-details" class="calendar-details-item">
            <p id="calendar-details-text">
                This is a public calendar of Salsa events in the Portland, OR area.<br><br>
                Every Monday we send out a Salsa Events Newsletter. You can subscribe to it at the bottom of the page.
            </p>
        </div>
    
        <div id="desktop-calendar-iframe-container">
            <iframe :src=desktopCalendarUrl frameborder="0" scrolling="no"></iframe>
        </div>

        <div id="mobile-calendar-iframe-container">
            <iframe :src=mobileCalendarUrl frameborder="0" scrolling="no"></iframe>
        </div>

        <!-- <div>
            <p id="calendar-subscribe-details">
                You can subscribe to this Google calendar by <a :href="calendarUrl" target="_blank">clicking here</a>.<br><br>
                If you would like to add an event to the calendar, please use <a :href="eventFormUrl" target="_blank">this form</a>.<br><br>
                You can subscribe to the weekly events newsletter below.
            </p>
        </div> -->
        <div id="subscribe-container">
            <SubscribeFormContainer />
        </div>
    </div>
</template>

<style scoped>
#calendar-container {
    width : 100%;  
    display: flex;
    flex-direction: column;
    gap: 2rem;
    align-items: center;
    justify-content: center;;
}

p {
    font-size: 1.25rem;
    line-height: 2rem;
}

#desktop-calendar-iframe-container {
    position: relative;
    width: 100%;
    height: auto !important;
    max-height: none !important;
    overflow: visible !important;
    display: block;
}

#desktop-calendar-iframe-container iframe {
    width: 100%;
    height: 600px;
    border: solid 1px #777;
}

#mobile-calendar-iframe-container {
    position: relative;
    width: 100%;
    height: auto !important;
    max-height: none !important;
    overflow: visible !important;
    display: none;
}

#mobile-calendar-iframe-container iframe {
    width: 100% !important;
    max-width: 100% !important;
    height: 400px;
    border: 0;
    border: solid 1px #777
}

#subscribe-container {
    flex: 1;
    width: 100%;
}

@media (max-width: 767px) {

    #desktop-calendar-iframe-container {
        display: none;
    }

    #mobile-calendar-iframe-container {
        display: block;
    }

    h3 {
        font-size: 1.65rem;
    }

    p, a {
        font-size: 1rem;
        line-height: 1.5rem;
    }
}
</style>