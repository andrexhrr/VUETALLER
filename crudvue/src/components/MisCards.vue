<template>
    <div class="contenedor">

        <div v-for="pais in paises" :key="pais.id" class="carta">
            <img :src="require(`@/assets/${pais.url}`)" alt="" class="imagen-contenedor">
            <div @click="mostrarPais(pais.nombre)" class="nombre-contenedor">{{ pais.nombre }}</div>
            <div v-if="pais.habitantes > tazaHabitantesMinima" class="habitantes-contenedor verde">{{ pais.habitantes }}</div>
            <div v-else class="habitantes-contenedor rojo">{{ pais.habitantes }}</div>
        </div>

    
    </div>
</template>

<script>
export default {
    name: 'MiCards',

    //   Aquí inicializo mis variables
    data() {
        return {
            tazaHabitantesMinima: 10000000,
            paises: [
                {
                    id: 1,
                    nombre: "NORUEGA",
                    url: "paisaje-1.png",
                    habitantes: "9'567.890"
                },
                {
                    id: 2,
                    nombre: "DINAMARCA",
                    url: "paisaje-2.jpg",
                    habitantes: 11567890
                },
                {
                    id: 3,
                    nombre: "CANADA",
                    url: "paisaje-3.jpg",
                    habitantes: 16590890
                },
                {
                
                    id: 4,
                    nombre: "EGIPTO",
                    url: "egipto.webp",
                    habitantes: 109000000
                },
                {
                    id: 5,
                    nombre: "SUIZA",
                    url: "suiza.avif",
                    habitantes: 8700000
                },
                
                {
                    id: 6,
                    nombre: "INDIA",
                    url: "India.webp",
                    habitantes: 1425000000
                },
                {
                    id: 7,
                    nombre: "MÉXICO",
                    url: "mexico.jpg",
                    habitantes: 128000000
                },
                {
                    id: 8,
                    nombre: "SUDÁFRICA",
                    url: "sudafrica.jpg",
                    habitantes: 61000000
                },
                {
                    id: 9,
                    nombre: "ITALIA",
                    url: "italia.webp",
                    habitantes: 59000000
                },
                {
                    id: 10,
                    nombre: "ESPAÑA",
                    url: "esapaña.jpeg",
                    habitantes: 47500000
                },
                {
                    id: 11,
                    nombre: "TURQUÍA",
                    url: "turquia.jpg",
                    habitantes: 86000000
                },
                {
                    id: 12,
                    nombre: "PERÚ",
                    url: "peru.jpg",
                    habitantes: 33500000
                }
            

            ]
        }
    },

    //Aquí van las funciones
    methods: {
        mostrarPais(pais) {
            alert("CLIC EN EL PAIS " + pais);
            // alert("HOLA " + this.nombre);
        }
    },

    //INICIALIZADOR
    created() {
        // this.hola();
    }
}
</script>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

.contenedor {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 50px 45px;
    height: 300px;
}

.carta {

    width: 100%;
    height: 100%;
    box-shadow: rgba(0, 0, 0, 0.35) 0px 5px 15px;
    border-radius: 5% 5% 0 0;

}

.imagen-contenedor {
    width: 100%;
    height: 80%;
    margin: 0;
    object-fit: cover;
    object-position: center center;
    border-radius: 5% 5% 0 0;
    margin-bottom: 15px;
}

.imagen-contenedor:hover {
    background-image: rgba(0, 0, 0, 0.6);
    cursor: pointer;
}

.nombre-contenedor {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 10%;
    background-color: darkgreen;
    color: white;
    cursor: pointer;
}

.habitantes-contenedor {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 10%;
    color: white;
}

.verde{
    background-color: rgb(0, 69, 0);
}

.rojo{
    background-color: rgb(241, 5, 5);
}
</style>
