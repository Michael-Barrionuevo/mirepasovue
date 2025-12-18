<template>
    <img :src="imagen" alt="No hay imagen">
    <p>{{ texto }}</p>
  
</template>

<script>
export default {
    props:{
        texto:String,
        imagen:String

    }

}
</script>

<style>

    img{
        display: flex;
        width: 250px;
        height: 250px;
        margin: 20px;
    }

    p{
        text-align: center;
        font-family: 'Lucida Sans', 'Lucida Sans Regular', 'Lucida Grande', 'Lucida Sans Unicode', Geneva, Verdana, sans-serif;
    }

</style>