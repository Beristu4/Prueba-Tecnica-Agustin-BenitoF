<script setup>
import axios from 'axios';
import {ref, onMounted } from 'vue';
import Button from 'primevue/button';
import InputText from 'primevue/inputtext';


//Coloco mi URL
const apiUrl = "https://localhost:44379/api"


//Usuario
const userName = ref("");
//Saldo
const balance = ref(0);
//Variable para iniciar el juego
const gameStar = ref(false);
//Saldo Inicial
const initialBalance = ref(0);
//Resultado del Color
const colorResult = ref("");
//Resultado del numero
const numberResult = ref(null);
//Resultado del par o impar
const evenOddResult = ref("");
//Tipo de apuesta
const betType = ref("");
//Resultado de la ruleta
const roulleteResult = ref(null);
//Precio del resultado ganado
const prize = ref(0);
//Saldo a apostar
const betAmount = ref(0);
//variable para la apuesta inivial
const startPlay = ref(false);


const startGame = () => {
  console.log("Hola");
  if(initialBalance.value < 1){
    alert("El saldo tiene que ser mayor a 0")
  }else if(betAmount.value < 1){
    startPlay.value = true;
  }else {
    balance.value = initialBalance.value;
    gameStar.value = true;
  }
};


const loadBalance = () => {
  if (userName.value.trim() === "" || initialBalance.value == 0) {
    alert("Debe ingresar un nombre de usuario y un saldo a cargar");
    return;
  }
  userName.value = userName.value;
  balance.value = initialBalance.value;
  gameStar.value = true;
};


const saveBalance = async () =>{
  try{
    await axios.post(`${apiUrl}/Roullete/save-user?userName=${userName.value}&amount=${balance.value}`)
  }catch{
    alert("Usuario no encontrado. Inicia con saldo nuevo.");
  }
};

const placeBet = async () =>{
  try{

    //Comprobamo que tenga el aldo disponible para apostar
    //Llamamos al endpoitn del tiro de la Ruleta
    const response = await axios.get(`${apiUrl}/Roullete/spin`);
    roulleteResult.value = response.data;

    //Luego vamos a llamar al Endpoint que nos da el resultado de la Ruleta
    const betDto = {
      betType: betType.value,
      userName: userName.value,
      color:roulleteResult.value.color,
      evenOrOdd:roulleteResult.value.evenOdd,
      number:roulleteResult.value.number,
      amount:betAmount.value
    }

    const resultAmount = await axios.post(`${apiUrl}/Roullete/save-user-result`,betDto);
    prize.value = resultAmount.data.prizeNet;
    //Restamos el resultado ya sea si ganamos por perdimos al Saldo del Usuario
    balance.value += prize.value;

  }catch{

  }
};

const resetGame = () => {
  gameStar.value = false;
  userName.value = "";
  initialBalance.value = 0;
  balance.value = 0;
  prize.value = 0;
  betType.value = "";
  betAmount.value = 0;
  startPlay.value = false;
  roulleteResult.value = {};

};
onMounted(() => {
  const savedData = localStorage.getItem("rouletteGame");
  if (savedData) {
    const userData = JSON.parse(savedData);
    userName.value = userData.userName;
    balance.value = userData.balance;
  }
});
</script>

<template>
  <div class="min-h-screen flex justify-content-center align-items-center bg-gray-100">
    <div class="w-full md:w-6 lg:w-6">
      <div class="shadow-4 p-5 border-round-xl surface-card">
        <img src="../src//Img/roulete.jpg" alt="Imagen-Ruleta" style="margin: 0; width: 100%; border-top-left-radius: 3%; border-top-right-radius: 3%;">
        <h1 class="text-center mb-4">Juego de la Ruleta </h1>
        <div v-if="!gameStar" class="flex flex-column gap-4">
          <InputText v-model="userName" type="text" placeholder="Nombre de usuario" class="p-inputtext w-full"/>
          <InputText v-model.number="initialBalance" type="number" placeholder="Saldo inicial" class="p-inputtext w-full" :min="0" :mode="decimal"/>

          <div class="flex flex-column gap-3">
            <label v-if="startPlay" for="labelStart"> Saldo a Apostar</label>
             <InputText
                v-if="startPlay"
                v-model.number="betAmount"
                type="number"
                id="labelStart"
                placeholder="Saldo de apuesta"
                class="p-inputtext flex-1"
                :min="0" 
                :mode="decimal"
              />
            <Button @click="startGame" label="Iniciar Juego" class="w-full" />
            <div class="flex gap-2">
              <Button label="Cargar saldo" class="p-button-info flex-1" @click="loadBalance" />
            </div>
          </div>
        </div>

        <!-- Juego en curso -->
        <div v-else class="flex flex-column gap-4">
          <div class="text-center">
            <p>👤 Usuario: <strong>{{ userName }}</strong></p>
            <p>💰 Saldo: <strong>{{ balance }}</strong></p>
          </div>

          <div class="flex flex-column gap-3">
            <h2 class="text-center">Hacer una apuesta</h2>
            <InputText v-model.number="betAmount" type="number" placeholder="Monto a apostar" class="p-inputtext" :min="0" :mode="decimal"/>

            <select v-model="betType" class="p-inputtext">
              <option disabled value="">Seleccione tipo de apuesta</option>
              <option value="Color">Color</option>
              <option value="EvenOdd">Par/Impar + Color</option>
              <option value="NumberColor">Número + Color</option>
            </select>

            <div v-if="betType === 'Color'" class="flex flex-column gap-2">
              <select v-model="colorResult" class="p-inputtext">
                <option value="Rojo">Rojo</option>
                <option value="Negro">Negro</option>
              </select>
            </div>

            <div v-if="betType === 'EvenOdd'" class="flex flex-column gap-2">
              <select v-model="betParity" class="p-inputtext">
                <option value="Par">Par</option>
                <option value="Impar">Impar</option>
              </select>
              <select v-model="colorResult" class="p-inputtext">
                <option value="Rojo">Rojo</option>
                <option value="Negro">Negro</option>
              </select>
            </div>

            <div v-if="betType === 'NumberColor'" class="flex flex-column gap-2">
              <input v-model.number="betNumber" type="number" min="0" max="36" placeholder="Número (0-36)" class="p-inputtext" />
              <select v-model="colorResult" class="p-inputtext">
                <option value="Rojo">Rojo</option>
                <option value="Negro">Negro</option>
              </select>
            </div>

            <Button label="Apostar" class="p-button-success w-full" @click="placeBet" />
          </div>

          <div v-if="roulleteResult && roulleteResult.number !== undefined && roulleteResult.color && roulleteResult.evenOdd" class="text-center">
            <h2>Resultado de la ruleta</h2>
            <p>🎲 Número: {{ roulleteResult.number }}</p>
            <p>🎨 Color: {{ roulleteResult.color }}</p>
            <p>➗ Par/Impar: {{ roulleteResult.evenOdd == "Even" ? "Par" : "Impar" }}</p>
            <p class="font-bold" :class="prize > 0 ? 'text-green-600' : 'text-red-500'">
              {{ prize > 0 ? `Ganaste ${prize}` : `Perdiste ${betAmount}` }}
            </p>
          </div>

          <div class="flex gap-2">
            <Button label="Guardar Saldo" class="p-button-warning flex-1" @click="saveBalance" />
            <Button label="Salir" class="p-button-secondary flex-1" @click="resetGame" />
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<style scoped>
</style>
