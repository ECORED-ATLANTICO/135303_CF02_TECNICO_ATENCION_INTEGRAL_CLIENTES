<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
  
      #Actividad                
        <Actividad :cuestionario="cuestionario"/>
  
  </template>

<script>
import Actividad from 'ecored-pkg-fliz/plugin/components/actividad/Actividad.vue'
export default {
  name: 'ActividadDidactica',
  components: {
    Actividad,
  },
  data: () => ({
    cuestionario: {
      tema: 'Aplicación de protocolos de servicio al cliente',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> valorar la apropiación de los protocolos de servicio, el uso de recursos tecnológicos y la normatividad de seguridad de la información, promoviendo una atención incluyente y de calidad en el proceso de contacto con el cliente.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!.',
      titulo_reprobado: 'VUELVA A INTENTARLO.',
      preguntas: [
        {
          id: 1,
          texto:
            'Según el componente formativo, ¿cuáles son las tres características de un sistema eficaz de atención al cliente?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Rapidez, independencia de las comunicaciones respecto del canal e identificación del tipo de comunicación del cliente.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Bajo costo, publicidad constante y reducción de personal.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Atención presencial, inventario físico y facturación inmediata.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Automatización total, eliminación de canales y comunicación unidireccional.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'El componente identifica la rapidez, la independencia de las comunicaciones respecto del canal y la identificación del tipo de comunicación del cliente.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 2,
          texto: '¿Qué son los canales de atención al cliente?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Los medios que la empresa pone a disposición para que los clientes se comuniquen y soliciten soporte o presenten reclamaciones.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Los procedimientos internos utilizados para contratar colaboradores.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Los documentos que describen los precios y descuentos de los productos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Los equipos que se utilizan exclusivamente para almacenar información.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Los canales son medios de comunicación que la empresa dispone para que los clientes contacten, soliciten soporte o presenten reclamaciones.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 3,
          texto:
            '¿Qué aspecto debe tenerse presente al hablar de recursos tecnológicos para atender al cliente?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'No se limitan a los computadores; incluyen dispositivos y herramientas que apoyan la atención.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Se refieren únicamente a los equipos de escritorio de la organización.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Solo se utilizan para almacenar archivos contables.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Reemplazan la necesidad de conocer las necesidades del cliente.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'El componente enfatiza que los recursos tecnológicos no son solo computadores y que su manejo incluye dispositivos, automatización e inteligencia artificial.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 4,
          texto:
            '¿Qué acciones recomienda el componente para gestionar los recursos tecnológicos de atención al cliente?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Estudiar y conocer a los clientes, establecer lazos con ellos y utilizar la tecnología a favor de la atención.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Evitar el contacto con los clientes y automatizar todas las decisiones.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Concentrar la información en dispositivos personales sin control.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Utilizar tecnología únicamente para promocionar productos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'El manejo de estos recursos contempla conocer a los clientes, establecer lazos con ellos y utilizar la tecnología a favor de sus necesidades.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 5,
          texto:
            '¿Cuál es el propósito de la norma ISO 27002 en el contexto del componente formativo?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Orientar medidas y controles para proteger la seguridad de la información.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Definir los precios y las condiciones comerciales del portafolio.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Establecer las técnicas de comunicación corporal de los agentes.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Determinar la jerarquía de los cargos del área de servicio.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La ISO 27002 se presenta como un estándar de seguridad de la información que orienta medidas para proteger los datos de clientes y empresas.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 6,
          texto: '¿Para qué sirve una copia de seguridad o backup?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Para disponer de una copia de los datos y recuperarlos cuando sea necesario.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Para permitir que cualquier persona consulte los datos del cliente.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Para eliminar los archivos originales después de cada atención.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Para reemplazar las contraseñas de acceso a los sistemas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La copia de seguridad permite contar con una copia de los datos y recuperarlos cuando sea necesario.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 7,
          texto:
            '¿Qué ventaja ofrece el almacenamiento en la nube o cloud storage, según el componente?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Facilita el acceso a la información y contribuye a proteger los datos del cliente.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Impide el acceso a la información desde distintos dispositivos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Elimina la necesidad de establecer controles de acceso.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Permite guardar información sin considerar su seguridad.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'El almacenamiento en la nube se caracteriza por facilitar el acceso a la información y ofrecer protección de los datos del cliente.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 8,
          texto:
            '¿Cuál es el beneficio principal de centralizar la información?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Evitar que los datos estén dispersos en varios programas con diferentes métodos de acceso.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Permitir que todos los colaboradores utilicen las mismas claves personales.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Duplicar los registros en múltiples plataformas sin control.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Eliminar la identificación de los responsables de la información.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La centralización evita que los datos estén dispersos en diferentes programas y facilita su acceso y gestión.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 9,
          texto:
            '¿Qué debe caracterizar el acceso a las carpetas protegidas con contraseñas que contienen datos de clientes?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Que solo el personal autorizado tenga acceso y conozca las claves correspondientes.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Que las claves se compartan con todos los usuarios externos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Que las carpetas estén disponibles públicamente para facilitar consultas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Que cada cliente pueda modificar los registros de otros usuarios.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'El componente recomienda organizar los datos en carpetas individuales con claves específicas, conocidas y utilizadas por el personal autorizado.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 10,
          texto:
            '¿Qué función cumplen los medios electrónicos certificados, como la firma electrónica, en las transacciones?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Permiten realizar acuerdos y aprobaciones mediante tecnologías seguras y protegidas.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Eliminan la necesidad de verificar la identidad del firmante.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Hacen públicos los documentos para facilitar su consulta.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Sustituyen el portafolio de productos y servicios.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Los medios electrónicos certificados permiten realizar acuerdos y aprobaciones con tecnologías seguras y proteger los archivos y la veracidad del firmante.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 11,
          texto:
            '¿Qué información debe incluir el portafolio en el apartado de información de contacto?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Los medios por los cuales los clientes pueden comunicarse con la empresa.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Únicamente la historia y los antecedentes de la organización.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Solo los precios de los productos y las formas de pago.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Exclusivamente los nombres de los socios y proveedores.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La información de contacto debe presentar las formas de comunicación disponibles, como página web, correo, teléfonos, WhatsApp y redes sociales.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 12,
          texto:
            'Una empresa desea que su portafolio permita conocer las condiciones de compra y pago. ¿Qué apartado debe desarrollar?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Información de la negociación.',
              esCorrecta: true,
            },
            { id: 'b', texto: 'Información de contacto.', esCorrecta: false },
            {
              id: 'c',
              texto: 'Reseña histórica de la empresa.',
              esCorrecta: false,
            },
            { id: 'd', texto: 'Estructura organizacional.', esCorrecta: false },
          ],
          mensaje_correcto:
            'La información de la negociación especifica valores, descuentos, formas de pago y condiciones de pago.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 13,
          texto:
            '¿Qué describe la misión de una empresa dentro del portafolio?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'El objetivo general, la razón de ser y el propósito de la empresa.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Lo que la empresa espera alcanzar en un horizonte de varios años.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'La lista de productos disponibles y sus precios.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Los medios utilizados para recibir solicitudes de los clientes.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La misión expresa el objetivo general, la razón de ser y el propósito de la empresa.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 14,
          texto:
            '¿Cuál es la diferencia entre información y comunicación según el modelo presentado en el componente?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'La información es unidireccional y la comunicación es bidireccional porque permite retroalimentación.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'La información es bidireccional y la comunicación es unidireccional.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Ambas son unidireccionales y no permiten respuesta.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Ambas se limitan a transmitir mensajes escritos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La información se presenta en una sola dirección, mientras que la comunicación permite que el receptor responda y exista retroalimentación.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 15,
          texto:
            'Un cliente no comprende un mensaje porque el agente utiliza términos técnicos que desconoce. ¿Qué tipo de barrera de comunicación se presenta?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Barrera semántica.', esCorrecta: true },
            { id: 'b', texto: 'Barrera física.', esCorrecta: false },
            { id: 'c', texto: 'Barrera psicológica.', esCorrecta: false },
            { id: 'd', texto: 'Barrera actitudinal.', esCorrecta: false },
          ],
          mensaje_correcto:
            'La barrera semántica se relaciona con el lenguaje, los idiomas o las lenguas que dominan el emisor y el receptor.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 16,
          texto:
            '¿Cuál es una técnica de comunicación efectiva oral señalada en el componente?',
          imagen: '@/assets/actividad/imagen4.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Cuidar las palabras, el tono y el volumen de voz.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Evitar el intercambio de ideas durante la conversación.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Utilizar expresiones ambiguas para mantener la atención.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Elevar el volumen de voz para imponer el mensaje.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La comunicación efectiva oral requiere cuidar las palabras, el tono y el volumen de voz, además de mantener un nivel emocional adecuado.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 17,
          texto:
            'Durante una atención presencial, ¿qué elementos hacen parte de la comunicación efectiva no verbal?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Lenguaje corporal, contacto visual y gestos del rostro.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Precios, descuentos y formas de pago.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Ortografía, puntuación y estructura del texto.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Velocidad de conexión y disponibilidad del sistema.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La comunicación no verbal contempla el lenguaje corporal, el contacto visual y el cuidado de los gestos faciales.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 18,
          texto:
            '¿Cuál actuación favorece una comunicación efectiva y asertiva con el cliente?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Permitir que el cliente hable, escuchar sin interrumpir y responder con empatía.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Cambiar de tema cuando el cliente expresa una inconformidad.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Juzgar las opiniones del cliente antes de comprenderlas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Convertir la conversación en un monólogo del agente.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La comunicación asertiva requiere permitir que el cliente se exprese, identificar el momento de intervenir y actuar con empatía.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 19,
          texto:
            '¿Cuál es una finalidad del protocolo de atención y servicio al cliente?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Unificar criterios y orientar la conducta y los procedimientos de los colaboradores en los distintos canales.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Establecer únicamente las metas comerciales del área de ventas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Reemplazar la capacitación de los colaboradores nuevos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Definir las preferencias personales de cada cliente.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'El protocolo unifica criterios y describe cómo deben actuar los colaboradores en la atención, además de servir como guía de capacitación.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
        {
          id: 20,
          texto:
            '¿Qué caracteriza una relación interpersonal adecuada con una persona en condición de discapacidad?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Ofrecer un trato digno y respetuoso, utilizar lenguaje adecuado y evitar términos excluyentes.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Dirigirse siempre al acompañante y no a la persona atendida.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Tocar sus ayudas técnicas sin solicitar autorización.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Tomar decisiones por la persona para agilizar la atención.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'El componente señala que las relaciones deben basarse en un trato digno y respetuoso, con lenguaje adecuado y sin expresiones excluyentes.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo e inténtelo otra vez.',
        },
      ],
      mensaje_final_aprobado:
        '¡Excelente! Ha superado la actividad y demuestra apropiación de los contenidos del componente formativo Protocolos de servicio al cliente. Reconoce los conceptos y puede relacionarlos con situaciones de atención al cliente.',
      mensaje_final_reprobado:
        'Aún puede fortalecer sus conocimientos. Le recomendamos volver a revisar el componente formativo e intentar nuevamente la actividad didáctica.',
    },
  }),
}
</script>
