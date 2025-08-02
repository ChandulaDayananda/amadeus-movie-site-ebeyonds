<template>
  <section class="contact-map">
    <div class="contact-form-box">
      <h2>How to reach us</h2>
      <p>Lorem ipsum dolor sit amet, consetetur.</p>
      <form ref="contactForm" @submit.prevent="handleSubmit" novalidate>
        <div class="form-row">
          <div>
            <label for="firstName">First Name *</label>
            <input id="firstName" v-model="form.firstName" :class="{ 'has-error': errors.firstName }" type="text"/>
            <p v-if="errors.firstName" class="error-message">{{ errors.firstName }}</p>
          </div>
          <div>
            <label for="lastName">Last Name *</label>
            <input id="lastName" v-model="form.lastName" :class="{ 'has-error': errors.lastName }" type="text"/>
            <p v-if="errors.lastName" class="error-message">{{ errors.lastName }}</p>
          </div>
        </div>
        <label for="email">Email *</label>
        <input id="email" v-model="form.email" :class="{ 'has-error': errors.email }" type="email"/>
        <p v-if="errors.email" class="error-message">{{ errors.email }}</p>

        <label for="telephone">Telephone</label>
        <input id="telephone" v-model="form.telephone" type="tel"/>

        <label for="message">Message *</label>
        <textarea id="message" v-model="form.message" :class="{ 'has-error': errors.message }"></textarea>
        <p v-if="errors.message" class="error-message">{{ errors.message }}</p>

        <div class="form-row" style="margin-top: 18px;">
          <p class="note">* Required fields</p>
        </div>

        <div class="form-row checkbox-row">
          <input type="checkbox" id="agree" v-model="form.agree"/>
          <label for="agree" class="agree-label">I agree to the Terms & Conditions</label>
        </div>

        <div class="button-row">
          <button type="submit">SUBMIT</button>
        </div>
      </form>
    </div>
    <div class="map-box">
      <iframe
          title="Amadeus IT Group HQ"
          src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3036.009425349174!2d-3.63345368460295!3d40.45214847936103!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0xd422f3659918739%3A0x6294334a50b865b3!2sAmadeus%20IT%20Group!5e0!3m2!1sen!2slk!4v1693636363636!5m2!1sen!2slk"
          width="100%"
          :height="mapHeight"
          style="border:0;"
          allowfullscreen=""
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
      ></iframe>
    </div>
  </section>
</template>

<script setup>
import {reactive, ref, onMounted, nextTick} from 'vue';

const form = reactive({
  firstName: '', lastName: '', email: '', telephone: '', message: '', agree: false
});
const errors = reactive({});
const mapHeight = ref(500);

const contactForm = ref(null);

function handleSubmit() {
  errors.firstName = form.firstName ? '' : 'First name is required.';
  errors.lastName = form.lastName ? '' : 'Last name is required.';
  errors.email = /^[\w.-]+@[\w.-]+\.[A-Za-z]{2,}$/.test(form.email) ? '' : 'Valid email required.';
  errors.message = form.message ? '' : 'Message is required.';

  if (!form.firstName || !form.lastName || !form.email || !form.message) return;
  alert(
      `Form submitted:
First Name: ${form.firstName}
Last Name: ${form.lastName}
Email: ${form.email}
Telephone: ${form.telephone}
Message: ${form.message}
Agreed: ${form.agree ? 'Yes' : 'No'}`
  );
}

function syncMapHeight() {
  nextTick(() => {
    if (contactForm.value) {
      mapHeight.value = contactForm.value.offsetHeight;
    }
  });
}

onMounted(syncMapHeight);
window.addEventListener('resize', syncMapHeight);
</script>

<style scoped lang="scss">
@import '@/styles/variables';

.contact-map {
  background: #181d23;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  gap: 48px;
  padding: 60px 4vw 72px 4vw;

  @media (max-width: 1024px) {
    flex-direction: column;
    align-items: stretch;
    gap: 38px;
  }
}


.contact-form-box {
  background: none !important;
  box-shadow: none !important;
  border-radius: 0 !important;
  padding: 34px 0 0 0;
  flex: 1 1 350px;
  max-width: 50%;
  min-width: 50%;
  color: #fff;

  h2 {
    font-size: 2rem;
    font-weight: 700;
    margin: 0 0 38px 0;
    letter-spacing: 1px;
    color: #fff;
  }

  p {
    color: #bdbdbd;
    font-size: 1.09rem;
    margin-top: 0;
    margin-bottom: 34px;
    font-weight: 400;
  }

  form {
    display: flex;
    flex-direction: column;
    gap: 0;
    margin-top: 0;

    label {
      color: #babec9;
      font-size: 1.03rem;
      font-weight: 500;
      margin-bottom: 3px;
      margin-top: 9px;
    }

    input, textarea {
      width: 100%;
      padding: 13px 13px;
      background: #232935;
      color: #fff;
      border: 1.3px solid #21242a;
      border-radius: 7px;
      font-size: 1.08rem;
      transition: border-color 0.25s, background 0.23s;
      margin-bottom: 0;
      box-sizing: border-box;

      &:focus {
        border-color: $accent-color;
        background: #232c3b;
      }

      &.has-error {
        border-color: $error-color;
      }
    }

    textarea {
      min-height: 75px;
    }

    .form-row {
      display: flex;
      gap: 32px;
      align-items: flex-start;
      margin-bottom: 0;

      > div {
        flex: 1 1 0;
      }
    }

    .checkbox-row {
      display: flex !important;
      align-items: center !important;
      justify-content: flex-start !important;
      margin-top: 14px;
      gap: 8px !important;
      flex-wrap: nowrap !important;

      input[type="checkbox"] {
        width: 18px !important;
        height: 18px !important;
        accent-color: $accent-color;
        margin: 0 !important;
        flex-shrink: 0 !important;
      }

      .agree-label {
        margin: 0 !important;
        color: #bdbdbd;
        font-size: 1rem;
        line-height: 1.4;
        white-space: nowrap !important;
        flex-shrink: 0 !important;
      }
    }

    .button-row {
      display: flex;
      justify-content: flex-end;
      margin-top: 18px;
    }

    button {
      background: #FFD600;
      color: #232935;
      border: none;
      border-radius: 7px;
      font-weight: 700;
      font-size: 1.03rem;
      padding: 11px 30px;
      min-width: 120px;
      max-width: 160px;
      width: auto;
      box-shadow: 0 1px 8px 0 #ffd60053;
      transition: background 0.23s;
      cursor: pointer;
      letter-spacing: 1.2px;

      &:hover {
        background: #ffd600cc;
      }
    }

    .error-message {
      color: $error-color;
      font-size: .97rem;
      margin-top: 2px;
      margin-bottom: 0;
    }
  }
}

.map-box {
  display: flex;
  align-items: stretch;
  padding: 0;
  flex: 2 1 360px;
  min-width: 320px;
  margin-top: 18vh;
  width: 100%;
  max-width: 100%;

  iframe {
    width: 100% !important;
    height: 100%;
    min-height: 50vh;
    max-width: 100%;
    background: #222;
    border: none;
    display: block;
    object-fit: cover;
  }
}

@media (max-width: 1024px) {
  .contact-form-box, .map-box {
    max-width: 100%;
    min-width: 100%;
    padding: 0;
    border-radius: 0;
  }

  .map-box {
    margin-top: 0;
    width: 100%;

    iframe {
      min-height: 300px !important;
    }
  }

  .button-row {
    justify-content: flex-end;
  }
}

@media (max-width: 767px) {
  .contact-map {
    align-items: stretch;
    padding: 32px 3vw 44px 3vw;
  }

  .contact-form-box, .map-box {
    padding: 0;
    border-radius: 0;
    width: 100%;
    max-width: 100%;
  }

  .map-box {
    iframe {
      min-height: 250px !important;
      width: 100% !important;
      max-width: 100% !important;
    }
  }

  .form-row {
    flex-direction: column;
    gap: 12px !important;

    > div {
      width: 100%;

      input, textarea {
        width: 100% !important;
        box-sizing: border-box !important;
      }
    }

    &.checkbox-row {
      flex-direction: row !important;
      justify-content: flex-start !important;
      align-items: center !important;
      gap: 8px !important;
      margin-top: 14px;
      flex-wrap: nowrap !important;

      input[type="checkbox"] {
        width: 18px !important;
        height: 18px !important;
        margin: 0 !important;
        flex-shrink: 0 !important;
      }

      .agree-label {
        margin: 0 !important;
        color: #bdbdbd;
        font-size: 1rem;
        white-space: nowrap !important;
        flex-shrink: 0 !important;
      }
    }
  }

  form {
    input, textarea {
      width: 100% !important;
      box-sizing: border-box !important;
    }

    .button-row {
      justify-content: center !important;
      margin-top: 18px;
    }
  }
}

</style>
