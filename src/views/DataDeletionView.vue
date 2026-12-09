<script setup lang="ts">
import { onMounted } from 'vue'
import '@/styles/legal.css'

// Instrucciones para eliminar datos (URL que Meta pide en la app «Data deletion instructions»).
onMounted(() => window.scrollTo({ top: 0, behavior: 'smooth' }))
</script>

<template>
  <div class="privacy-policy">
    <div class="privacy-policy__container">
      <header class="privacy-policy__header">
        <h1 class="privacy-policy__title">Cómo eliminar tus datos</h1>
        <p class="privacy-policy__intro">
          Aquí explicamos cómo pedir que se borren los datos que Bakano Metrics (metrics.bakano.ec) guarda sobre ti, incluidos
          los que recibimos de Facebook o WhatsApp. Responsable: Negocios del Pacífico S.A. (Bakano), RUC 0993028428001.
        </p>
      </header>

      <section class="privacy-policy__section">
        <h2 class="privacy-policy__section-title">1. Si eres cliente de Bakano y conectaste Facebook o WhatsApp</h2>
        <ul class="privacy-policy__list">
          <li><strong>Desconectar WhatsApp:</strong> en Metrics, entra a Modo CRM → Ajustes → WhatsApp → «Desconectar». Borramos al instante el token de acceso de tu cuenta.</li>
          <li><strong>Quitar el acceso desde Facebook:</strong> en Facebook, entra a Configuración y privacidad → Configuración → Integraciones comerciales (o Apps y sitios web), elige «BAKANO APP TR» y toca «Eliminar».</li>
          <li><strong>Borrar todos tus datos:</strong> escríbenos a <strong>dreyes@bakano.ec</strong> con el asunto «Eliminar mis datos», desde el correo de tu cuenta, indicando el nombre de tu negocio. Antes puedes descargar tus datos desde Modo CRM → Ajustes → Exportar datos.</li>
        </ul>
      </section>

      <section class="privacy-policy__section">
        <h2 class="privacy-policy__section-title">2. Si un negocio te escribió usando Bakano</h2>
        <p>
          El negocio que te contactó es quien decide sobre tus datos. Pídele a ese negocio que los borre; puede hacerlo él
          mismo desde su Modo CRM y se borran también tus mensajes, conversaciones, oportunidades y notas. Si prefieres,
          escríbenos a <strong>dreyes@bakano.ec</strong> con el asunto «Eliminar mis datos», tu nombre, tu número de teléfono
          y el negocio que te escribió, y le haremos llegar tu pedido.
        </p>
      </section>

      <section class="privacy-policy__section">
        <h2 class="privacy-policy__section-title">3. Qué pasa después</h2>
        <ul class="privacy-policy__list">
          <li>Te confirmamos que recibimos el pedido en un máximo de 5 días hábiles.</li>
          <li>Borramos los datos en un plazo máximo de 30 días, salvo los que la ley nos obligue a conservar (por ejemplo, facturas).</li>
          <li>Te avisamos por correo cuando el borrado esté hecho.</li>
        </ul>
        <p>
          Más detalles en nuestra <RouterLink to="/politicas-privacidad">Política de Privacidad</RouterLink> y en las
          <RouterLink to="/condiciones-servicio">Condiciones del servicio</RouterLink>.
        </p>
      </section>
    </div>
  </div>
</template>
