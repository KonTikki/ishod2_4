<template>
    <q-page>
        <div class="q-pa-md">
            <div class="q-gutter-md" style="max-width: 300px">
                <q-input v-model="broj1" label="Unesi jedan broj" />
                <q-input v-model="broj2" label="Unesi drugi broj" />
            </div>
        </div>
        <div class="q-pa-md q-gutter-sm">
            <q-btn color="white" text-color="black" label="Zbroji" @click="zbroji()" />
        </div>
    </q-page>
</template>
<script setup>
import { ref } from 'vue';

const broj1=ref()
const broj2=ref()
function zbroji(){
    console.log(parseInt(broj1.value)+parseInt(broj2.value))
}
</script>