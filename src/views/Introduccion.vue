<template lang="pug">
.curso-main-container.introduccion
  BannerInterno
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.mb-5
    .titulo-principal.color-acento-contenido
      .titulo-principal__numero
        span
          i.fas.fa-info
      h1 Introducción

    .row.align-items-center.mb-5
      .d-none.d-lg-block.col-lg-3.col-xl-2
        figure(data-aos="fade-left")
          img(src="@/assets/curso/intro-icon.svg" alt="")
      .col-lg-9.col-xl-10
        p.mb-2 En el marco del componente formativo Protocolos de servicio al cliente, este recurso audiovisual presenta aspectos fundamentales relacionados con la aplicación de protocolos de atención y servicio, como elementos esenciales para garantizar una interacción adecuada con los clientes. A través de este material, se abordarán aspectos que permiten comprender la importancia de establecer pautas de comunicación, orientar la atención y brindar respuestas pertinentes a las necesidades de los usuarios.
        p.mb-0 Te invitamos a revisar el siguiente video e identificar los elementos que contribuyen al desarrollo de un servicio al cliente oportuno, organizado y de calidad.
    
    .titulo-sexto.color-acento-contenido.mb-4
      h5 Video 1.
      span Protocolos de servicio al cliente introducción

    figure.mb-5
      .video.mb-2
        iframe(width="560" height="315" src="https://www.youtube.com/embed/WLN6L02kbUA" title="Protocolos de servicio al cliente introducción" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen)


</template>

<script>
export default {
  name: 'Introduccion',
  data: () => ({}),
  mounted() {
    this.$nextTick(() => {
      this.$aosRefresh()
    })
  },
  updated() {
    this.$aosRefresh()
  },
}
</script>

<style lang="sass"></style>
