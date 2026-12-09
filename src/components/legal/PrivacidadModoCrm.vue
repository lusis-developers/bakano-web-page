<script setup lang="ts">
/**
 * Sección de la política de privacidad sobre Bakano Metrics y su Modo CRM
 * (WhatsApp Business Platform de Meta). Meta la revisa en App Review.
 * Usa las clases de src/styles/legal.css.
 */
</script>

<template>
  <section id="metrics-modo-crm" class="privacy-policy__section">
    <h2 class="privacy-policy__section-title">13. Bakano Metrics y Modo CRM (WhatsApp)</h2>
    <p>
      Bakano Metrics (metrics.bakano.ec) es la plataforma que usan nuestros clientes para ver sus resultados y, con el
      <strong>Modo CRM</strong>, para atender a sus propios contactos por WhatsApp y correo. En el Modo CRM, cada cliente de
      Bakano es el <strong>responsable</strong> de los datos de sus contactos y Negocios del Pacífico S.A. (Bakano) actúa como
      <strong>encargado del tratamiento</strong>: los trata por cuenta del cliente y solo siguiendo sus instrucciones.
    </p>

    <h3 class="privacy-policy__subsection-title">Qué datos tratamos</h3>
    <p>
      Nombre, teléfono, correo electrónico y empresa de los contactos; mensajes de WhatsApp enviados y recibidos; citas
      agendadas; notas, etiquetas y oportunidades de venta; y los campos que la persona llene en los formularios del cliente.
      Cuando un cliente conecta su cuenta de WhatsApp Business con su usuario de Facebook, guardamos los identificadores de
      su cuenta y de su número y un token de acceso, cifrado, para enviar y recibir mensajes en su nombre.
    </p>

    <h3 class="privacy-policy__subsection-title">Para qué los usamos</h3>
    <p>
      Para que el cliente reciba y conteste mensajes, organice sus contactos y su embudo de ventas, agende citas y envíe los
      mensajes y correos automáticos que él mismo configure. No usamos estos datos para fines propios, no los vendemos y no
      los usamos para publicidad de Bakano.
    </p>

    <h3 class="privacy-policy__subsection-title">Con quién se comparten</h3>
    <p>
      Solo con los proveedores que hacen posible el servicio: MongoDB Atlas (base de datos), Vercel (servidores), Resend
      (correo) y Meta (WhatsApp Business Platform, que actúa como encargado según sus condiciones de tratamiento de datos de
      WhatsApp Business). Estos proveedores pueden estar fuera de Ecuador y tratan los datos solo para prestar el servicio.
    </p>

    <h3 class="privacy-policy__subsection-title">Cuánto tiempo y cómo se borran</h3>
    <p>
      Mientras el cliente tenga el servicio activo. Si el cliente borra un contacto, se borran también sus mensajes,
      conversaciones, oportunidades y notas. Al terminar el servicio, el cliente puede descargar sus datos y luego los
      borramos en un plazo máximo de 30 días, salvo lo que la ley obligue a conservar. Las instrucciones para pedir el
      borrado están en <RouterLink to="/eliminacion-datos">bakano.ec/eliminacion-datos</RouterLink>.
    </p>

    <h3 class="privacy-policy__subsection-title">Seguridad</h3>
    <p>
      Acceso solo para usuarios autorizados del cliente y del equipo de Bakano, según su rol; tokens de WhatsApp cifrados; y
      conexiones cifradas (HTTPS). Cada correo automático lleva un enlace para dejar de recibirlos.
    </p>

    <h3 class="privacy-policy__subsection-title">Tus derechos si eres contacto de un cliente</h3>
    <p>
      Si quieres acceder, corregir o eliminar tus datos, escríbele primero al negocio que te contactó. También puedes
      escribirnos a <strong>dreyes@bakano.ec</strong> con la referencia «Protección de Datos» y le haremos llegar tu pedido.
      Las condiciones de uso de la plataforma están en
      <RouterLink to="/condiciones-servicio">bakano.ec/condiciones-servicio</RouterLink>.
    </p>
  </section>
</template>
