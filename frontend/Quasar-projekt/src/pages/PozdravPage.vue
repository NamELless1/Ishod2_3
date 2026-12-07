<template>
  <q-page padding>
     <q-input
        ref="imeRef"
        filled
        v-model="ime"
        label="Your name *"
        hint="Name and surname"
        lazy-rules
      />


    <div class="spremi">
      <q-btn
        type="submit"
        label="Save"
        class="q-mt-md"
        color="teal"
        @click="pozdrav"
      ></q-btn>

    <q-card>

      <q-card-section class="q-pt-none">
        Pozdrav, {{ ime }}!
      </q-card-section>
    </q-card>
  </div>
  </q-page>
</template>

<script setup>
//

import { ref } from 'vue'

const ime=ref('')

function pozdrav(){
  const ime=ime.value;
}
</script>
