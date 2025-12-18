<template>
    <div class="containerpoint">
        <h2>Puntaje: {{ puntaje }}    </h2>
        
        <h2>Intentos:{{ intento }}   </h2>
    </div>

  <div class="containerhijo1">
    <div v-for="(items, index) in pokemon" :key="index">
      <Componentehijo1 :imagen="items.imagen" :texto="items.texto" />
    </div>
  </div>

  <div>
    <Componentehijo2 />
  </div>

  <div>
    <button @click="jugar()">Jugar</button>
  </div>
</template>

<script>
import Componentehijo1 from "./Componentehijo1.vue";

import Componentehijo2 from "./Componentehijo2.vue";

import { consumirApiFacade } from "@/client/YesNoClient";

export default {
  components: {
    Componentehijo1,
    Componentehijo2,
  },

  methods: {
    async jugar() {
        let contadorAciertos = 0;
        this.intento+=1;

      for (let i = 0; i < this.pokemon.length; i++) {
        const respuesta = await consumirApiFacade();
        //console.log(respuesta);
        this.pokemon[i].texto = respuesta.answer;
        this.pokemon[i].imagen = respuesta.image;

        if(respuesta.answer === "yes"){
            contadorAciertos+=1;

        }
      }
      this.ActualizarPuntaje(contadorAciertos);
    },
    ActualizarPuntaje(contadorAciertos){
        if(contadorAciertos===3){
            this.puntaje +=5;

        }else if(contadorAciertos===2){
            this.puntaje +=2;

        }else if(contadorAciertos===1){
            this.puntaje +=1;

        }else if(contadorAciertos===0){
            this.puntaje +=0;

        }
    }
  },

  data() {
    return {
      pokemon: [
        {
          texto: "xxxxxxx",
          imagen:
            "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/1.svg",
        },
        {
          texto: "xxxxxxx",
          imagen:
            "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/2.svg",
        },
        {
          texto: "xxxxxxx",
          imagen:
            "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/3.svg",
        },
      ],
      intento:0,
      puntaje:0
    };
  },
};
</script>

<style>
.containerhijo1 {
  display: flex;
  flex-direction: row;
  text-align: center;
}

.containerpoint{
     display: flex;
        justify-content: space-around;
        flex-direction: row;
        gap: 180px;
}


</style>