<script setup lang="ts">
import { onMounted } from 'vue'
import '@/styles/legal.css'

// Condiciones del servicio de Bakano Metrics y su Modo CRM. Meta pide esta URL en la app.
onMounted(() => window.scrollTo({ top: 0, behavior: 'smooth' }))
</script>

<template>
  <div class="privacy-policy">
    <div class="privacy-policy__container">
      <header class="privacy-policy__header">
        <h1 class="privacy-policy__title">Condiciones del servicio</h1>
        <p class="privacy-policy__intro">
          Estas condiciones regulan el uso de <strong>Bakano Metrics</strong> (metrics.bakano.ec), incluido su
          <strong>Modo CRM</strong>, que presta Negocios del Pacífico S.A. (Bakano), RUC 0993028428001, con domicilio en
          Garzota 2, Guayaquil, Ecuador. Al usar la plataforma aceptas estas condiciones.
        </p>
      </header>

      <section class="privacy-policy__section">
        <h2 class="privacy-policy__section-title">1. El servicio</h2>
        <p>
          Bakano Metrics muestra los resultados de marketing y ventas de nuestros clientes. El Modo CRM les permite recibir y
          contestar mensajes de WhatsApp, organizar sus contactos y su embudo de ventas, agendar citas y enviar mensajes y
          correos automáticos. El acceso se da a los clientes que contratan los servicios de Bakano.
        </p>
      </section>

      <section class="privacy-policy__section">
        <h2 class="privacy-policy__section-title">2. Cuentas y accesos</h2>
        <ul class="privacy-policy__list">
          <li>Cada usuario es responsable de cuidar su contraseña y de lo que se haga con su cuenta.</li>
          <li>El administrador de cada cliente decide quién de su equipo tiene acceso.</li>
          <li>Avísanos de inmediato a <strong>dreyes@bakano.ec</strong> si crees que alguien entró sin permiso.</li>
        </ul>
      </section>

      <section class="privacy-policy__section">
        <h2 class="privacy-policy__section-title">3. WhatsApp y Meta</h2>
        <p>
          Para usar WhatsApp en el Modo CRM, el cliente conecta su propia cuenta de WhatsApp Business con su usuario de
          Facebook y autoriza a Bakano a enviar y recibir mensajes en su nombre. El cliente:
        </p>
        <ul class="privacy-policy__list">
          <li>Acepta y cumple las condiciones y políticas de WhatsApp Business y de mensajería de Meta.</li>
          <li>Paga directamente a Meta los mensajes que cobra Meta, con la forma de pago de su propia cuenta.</li>
          <li>Puede desconectar WhatsApp en cualquier momento desde Ajustes del Modo CRM o quitar el acceso desde la configuración de su negocio en Meta.</li>
        </ul>
      </section>

      <section class="privacy-policy__section">
        <h2 class="privacy-policy__section-title">4. Uso permitido</h2>
        <ul class="privacy-policy__list">
          <li>Escribir solo a contactos que dieron su permiso o con quienes el cliente tiene una relación que lo justifique.</li>
          <li>No enviar spam, mensajes engañosos ni contenido ilegal, y no suplantar a otras personas o marcas.</li>
          <li>No cargar datos sensibles (salud, datos biométricos, creencias, etc.) salvo que la ley lo permita y el cliente tenga base para ello.</li>
          <li>No intentar acceder a datos de otros clientes ni afectar el funcionamiento de la plataforma.</li>
        </ul>
        <p>Podemos suspender un acceso que incumpla estas reglas, avisando al cliente.</p>
      </section>

      <section class="privacy-policy__section">
        <h2 class="privacy-policy__section-title">5. Datos de los contactos</h2>
        <p>
          El cliente es el responsable de los datos de sus contactos y Bakano los trata por su cuenta como encargado, como
          explica nuestra <RouterLink to="/politicas-privacidad">Política de Privacidad</RouterLink>. El cliente puede
          descargar sus datos desde Ajustes del Modo CRM. Para pedir el borrado de datos, sigue las instrucciones de
          <RouterLink to="/eliminacion-datos">bakano.ec/eliminacion-datos</RouterLink>.
        </p>
      </section>

      <section class="privacy-policy__section">
        <h2 class="privacy-policy__section-title">6. Disponibilidad y responsabilidad</h2>
        <p>
          Hacemos lo razonable para que la plataforma funcione sin interrupciones, pero puede haber pausas por mantenimiento
          o por fallas de proveedores como Meta. El servicio se presta «tal cual»; no garantizamos resultados comerciales
          específicos, que dependen del uso de cada cliente.
        </p>
      </section>

      <section class="privacy-policy__section">
        <h2 class="privacy-policy__section-title">7. Cambios, fin del servicio y ley aplicable</h2>
        <p>
          Podemos actualizar estas condiciones y avisaremos de los cambios importantes. Al terminar el servicio, el acceso se
          cierra y los datos se borran como indica la Política de Privacidad. Estas condiciones se rigen por la ley de
          Ecuador. Para dudas, escríbenos a <strong>dreyes@bakano.ec</strong>.
        </p>
        <p>Última actualización: 9 de diciembre de 2026.</p>
      </section>
    </div>
  </div>
</template>
