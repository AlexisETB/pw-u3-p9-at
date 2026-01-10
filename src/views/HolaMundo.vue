<template>
  <h2>Hola Mundo</h2>
  <h1>Consultando datos del estudiante </h1>
  <button @click="presentarId">Mostrar Id del Estudiante:</button>
  <h3>{{ idEstudiante }}</h3>
  
</template>

<script>
export default {
    created(){
        console.log(this.$route);
        console.log(this.$route.params.id);
        console.log(this.$route.query.anio);
        console.log(this.$route.query.mes);
        console.log(this.$route.query.apellido);
        // this.idEstudiante=this.$route.params.id;  
    },
    data(){
        return{
            idEstudiante: null,
        }
    },
    methods: {
        presentarId(){
            this.idEstudiante=this.$route.params.id
        }
    }

}
</script>

<style>
button{
    width: 200px;
    height: 40px;
    background-color: rgb(3, 130, 41);
    color: white;
    border-radius: 8px;
    border: solid 1px ;
    cursor: pointer;
}
button:hover{
    background-color: rgb(11, 109, 52);
}
</style>