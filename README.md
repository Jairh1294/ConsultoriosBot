# 🦷 Automatizaciones n8n para consultorios dentales

Colección de flujos de trabajo para [n8n](https://n8n.io) que automatizan la atención a pacientes, el seguimiento y el control de insumos en un consultorio dental. Usan WhatsApp Business, Google Calendar, Google Sheets y Claude (Anthropic) como asistente de IA.

> Todos los flujos están en español y se distribuyen **sin credenciales**: cada valor sensible está marcado como `REEMPLAZAR_...`.

---

## 📦 Contenido

| # | Flujo | Disparador | Qué hace |
|---|-------|------------|----------|
| 1 | [Asistente dental por WhatsApp](./1-asistente-whatsapp-dental.json) | Mensaje entrante de WhatsApp | Agente de IA que responde dudas, agenda, cancela y reprograma citas, y registra cada contacto |
| 2 | [Recordatorios y seguimiento de pacientes](./2-recordatorios-seguimiento-pacientes.json) | [COMPLETAR] | [COMPLETAR] |
| 3 | [Control de inventario de insumos](./3-control-inventario-insumos.json) | Diario, 7:30 a. m. | Revisa el stock y avisa por WhatsApp al administrador si algún insumo está bajo |

---

## 1. Asistente dental por WhatsApp

Un agente de IA (Claude) que atiende a pacientes por WhatsApp como lo haría la recepción del consultorio.

**Flujo:**
```
WhatsApp (mensaje entrante) → Normalizar datos → Agente IA (Claude + memoria + herramientas) → Respuesta por WhatsApp
```

**Capacidades del agente:**
- Responde preguntas sobre horarios, dirección, servicios, doctores y formas de pago.
- Consulta disponibilidad y agenda citas en Google Calendar.
- Busca, cancela y reprograma citas existentes del paciente (identificadas por su teléfono).
- Consulta el historial del paciente y registra cada contacto en Google Sheets.
- Mantiene memoria de conversación por paciente (últimos 15 mensajes, usando el teléfono como clave).

**Reglas de seguridad incluidas en el prompt:**
- No da diagnósticos ni recomendaciones clínicas.
- Ante urgencias (dolor intenso, sangrado, trauma) deriva al teléfono de emergencias.
- Confirma día, hora y tratamiento antes de agendar.
- Si no puede resolver algo, avisa que alguien del equipo dará seguimiento.

**Herramientas del agente:**

| Herramienta | Servicio | Operación |
|-------------|----------|-----------|
| Consultar disponibilidad | Google Calendar | Listar eventos en un rango |
| Buscar cita del paciente | Google Calendar | Buscar citas futuras por teléfono |
| Agendar cita | Google Calendar | Crear evento |
| Cancelar cita | Google Calendar | Eliminar evento |
| Reprogramar cita | Google Calendar | Actualizar evento |
| Buscar historial del paciente | Google Sheets | Leer hoja `Pacientes` |
| Registrar contacto del paciente | Google Sheets | Insertar o actualizar en `Pacientes` |

---

## 2. Recordatorios y seguimiento de pacientes

[COMPLETAR: descripción, disparador, flujo y mensajes que envía]

---

## 3. Control de inventario de insumos

Revisa diariamente la hoja de inventario y envía una sola alerta por WhatsApp con todos los insumos que estén en o por debajo de su stock mínimo.

**Flujo:**
```
Disparador diario (7:30) → Leer hoja Inventario → Comparar stock vs. mínimo → ¿Hay alertas? → Enviar WhatsApp al administrador
```

**Ejemplo de mensaje:**
```
⚠️ Alerta de inventario del consultorio

Estos insumos están por agotarse:

• Guantes de nitrilo: quedan 2 cajas (mínimo 5)
• Anestesia local: quedan 8 cartuchos (mínimo 20)

Por favor reabastece lo antes posible.
```

---

## 🛠️ Requisitos

- Instancia de **n8n** (cloud o self-hosted) con los nodos de LangChain/IA disponibles.
- Cuenta de **WhatsApp Business Cloud API** en [Meta for Developers](https://developers.facebook.com/).
- Cuenta de **Google** con Calendar y Sheets (credenciales OAuth2 en n8n).
- API key de **Anthropic** para el modelo Claude.

---

## 📊 Estructura de Google Sheets

Usa un solo documento de Google Sheets con estas pestañas:

**Pestaña `Pacientes`** (flujo 1)

| Telefono | Nombre | UltimoContacto | UltimoMensaje | Notas |
|----------|--------|----------------|---------------|-------|

**Pestaña `Inventario`** (flujo 3)

| Insumo | StockActual | StockMinimo | UnidadMedida | Proveedor | UltimaActualizacion |
|--------|-------------|-------------|--------------|-----------|---------------------|

> Los nombres de columna deben coincidir exactamente (mayúsculas y sin acentos).

---

## 🚀 Instalación

1. **Importa los flujos:** en n8n, *Workflows → Import from File* y selecciona cada `.json`.
2. **Crea las credenciales** en n8n: WhatsApp Business (API y Trigger), Google Calendar OAuth2, Google Sheets OAuth2 y Anthropic.
3. **Reemplaza los marcadores** (ver tabla siguiente).
4. **Selecciona tus recursos reales:** abre cada nodo de Google Calendar y Google Sheets y elige tu calendario y hoja desde el selector.
5. **Personaliza el prompt** del nodo *Agente del consultorio dental* con los datos reales del consultorio.
6. **Configura el webhook** de WhatsApp en Meta for Developers apuntando a la URL del nodo *Recibir mensaje de WhatsApp*.
7. **Prueba** cada flujo manualmente y luego actívalo.

### Marcadores a reemplazar

| Marcador | Dónde | Qué poner |
|----------|-------|-----------|
| `REEMPLAZAR_CREDENCIAL` | Todos los nodos con credenciales | Se resuelve al seleccionar la credencial en n8n |
| `REEMPLAZAR_PHONE_NUMBER_ID` | Nodos de envío de WhatsApp | Phone Number ID (Meta → WhatsApp → API Setup) |
| `REEMPLAZAR_SPREADSHEET_ID` | Nodos de Google Sheets | ID del documento (está en la URL de la hoja) |
| `REEMPLAZAR_TELEFONO_ADMIN` | Flujo 3 | WhatsApp del administrador, con código de país (ej. `5215512345678`) |
| `REEMPLAZAR_WEBHOOK_ID` | Flujo 1 | n8n lo genera al importar |
| `[NOMBRE DEL CONSULTORIO]`, `[DIRECCIÓN COMPLETA]`, etc. | Prompt del agente | Datos reales del consultorio |

---

## ⚠️ Consideraciones y limitaciones

- **Ventana de 24 horas de WhatsApp:** la API de WhatsApp solo permite mensajes de texto libre si el destinatario escribió en las últimas 24 h. Para alertas al administrador o mensajes iniciados por el consultorio, usa una **plantilla aprobada** por Meta.
- **Solo mensajes de texto:** el flujo 1 lee `text.body`; audios, imágenes o ubicaciones no se procesan y pueden generar error.
- **Zona horaria:** configura la zona horaria de la instancia o del flujo en n8n (por ejemplo `America/Mexico_City`) para que el disparador diario y las citas usen la hora correcta.
- **Memoria en buffer:** la memoria del agente vive en la instancia de n8n y se pierde al reiniciarla. Para producción, considera una memoria persistente (Postgres o Redis).
- **Modelo de IA:** verifica en el selector de n8n que el modelo configurado esté disponible en tu cuenta de Anthropic.

## 🔒 Privacidad

Estos flujos manejan datos personales y de salud de pacientes. Antes de usarlos en producción:
- Publica un aviso de privacidad y obtén el consentimiento de los pacientes, conforme a la legislación aplicable (en México, la LFPDPPP).
- Restringe el acceso a la hoja de Google Sheets y al calendario.
- **Nunca subas credenciales, IDs reales ni datos de pacientes al repositorio.**

---

## 📄 Licencia

[MIT / la que elijas]

## 🤝 Contribuciones

Se aceptan issues y pull requests con mejoras, correcciones o nuevos flujos.
