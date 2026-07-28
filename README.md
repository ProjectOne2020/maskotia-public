<div align="center">
  
  # 🐾 MaskotIA - El Ecosistema Operativo de Salud Animal
  
  **Infraestructura Fullstack B2B2C para Clínicas, Tutores y Servicios Veterinarios impulsada por IA Determinista.**

  [![Next.js](https://img.shields.io/badge/Next.js-16.2.4-black?logo=next.js)](https://nextjs.org/)
  [![React](https://img.shields.io/badge/React-19.2.4-blue?logo=react)](https://react.dev/)
  [![Supabase](https://img.shields.io/badge/Supabase-RLS_Secured-green?logo=supabase)](https://supabase.com/)
  [![Llama 3.3](https://img.shields.io/badge/AI-Llama_3.3_via_Groq-orange)](#)
  [![Stripe Connect](https://img.shields.io/badge/Payments-Stripe_Connect-indigo?logo=stripe)](https://stripe.com/)
  [![Facturapi](https://img.shields.io/badge/Billing-Facturapi_CFDI-yellow)](#)

  <br />

  [🌐 Visitar MaskotIA Oficial](https://maskotia.com)

  🌐 *Read this in [English](README-en.md)*

</div>

---

## 📑 Índice de Arquitectura
1. [La Visión del Ecosistema](#-la-visión-del-ecosistema)
2. [Gestión Clínica Avanzada (B2B Core)](#-gestión-clínica-avanzada-b2b-core)
3. [El Ecosistema del Tutor (B2C)](#-el-ecosistema-del-tutor-b2c)
4. [Marketplace, Cuidadores y Adopciones](#-marketplace-cuidadores-y-adopciones)
5. [Modelo de Negocio (El Candado Freemium)](#-modelo-de-negocio-el-candado-freemium)
6. [Stack Tecnológico y Seguridad](#-stack-tecnológico-y-seguridad)

---

## 🚀 La Visión del Ecosistema

MaskotIA trasciende el software de gestión tradicional. Es un entorno de tres puntas:
- **Para Clínicas (B2B):** Automatización extrema con IA, facturación electrónica y gestión multi-sede.
- **Para Tutores (B2C):** Un historial médico gamificado, interactivo y portátil.
- **Para Terceros (P2P):** Marketplace para vendedores, paseadores y adopciones con retención financiera (Escrow).

Diseñado bajo la estrategia **Freemium B2B2C**, el software se distribuye gratuitamente a veterinarios independientes, adquiriendo automáticamente a miles de dueños de mascotas a un Costo de Adquisición (CAC) de $0.

---

## 🏥 Gestión Clínica Avanzada (B2B Core)

El núcleo B2B automatiza la operación diaria reduciendo la carga administrativa a cero.

*   **VetVoice y SOAP Inteligente:** El veterinario dicta la consulta mediante *Web Speech API* (procesamiento local sin comprometer privacidad). La IA (Llama 3.3 vía Groq) estructura el texto crudo bajo el formato médico universal SOAP.
*   **Seguridad Clínica Determinista (El Guardián):** Antes de guardar, un motor de reglas (hardcoded) evalúa la dosis extraída, raza (ej. alerta de Ivermectina en mutación MDR1), especie y estado reproductivo. Los riesgos detectados bloquean la UI y exigen una firma de auditoría inmutable (`clinical_overrides`).
*   **Gestión Multi-Sede y Equipo:** Las cuentas `clinic_admin` pueden crear sucursales (`child_orgs`), unificar inventarios y asignar permisos granulares (`vet`, `assistant`) protegidos por validaciones RLS.
*   **Inventario Inteligente y Re-abastecimiento:** Control de caducidad con *Cron jobs* automatizados que envían alertas Push a 30, 15, 7 y 1 días del vencimiento. Incluye cotización B2B directa con laboratorios.
*   **Compliance Fiscal (Facturación Automatizada):** Integración nativa con **Facturapi** (México) para emitir facturas CFDI 4.0 al instante (SAT 85121600). Fallback automático a Alegra/Siigo para Colombia.

---

## 📱 El Ecosistema del Tutor (B2C)

La experiencia del dueño de la mascota está optimizada para la retención y el cuidado preventivo.

*   **Línea de Tiempo Médica y Health Score:** El historial clínico se traduce a un *Timeline* visual (Consultas 🩺, Vacunas 💉). Un widget propietario calcula un índice de salud gamificado (`health_score`).
*   **Triage Clínico Asistido por IA:** En caso de emergencia, el tutor ingresa síntomas y el LLM evalúa el contexto de la mascota, devolviendo uno de cuatro niveles de urgencia y sugiriendo el agendamiento de una videoconsulta.
*   **PetVoice (Diario Animado):** Usando Llama-3.1-8b, el sistema genera mensajes empáticos en primera persona desde la perspectiva de la mascota (ej. *"No olvides mi vacuna, quiero seguir fuerte"*), utilizando refuerzo psicológico positivo para asegurar el cumplimiento médico.
*   **Recetas Criptográficas Inmutables:** Los PDFs de las recetas incluyen un código QR firmado con HMAC-SHA256, entregados asíncronamente vía Email y Notificaciones Push (Service Worker PWA).
*   **Motor de Prevención Cron:** Tareas automatizadas evalúan a diario los esquemas de vacunación. Disparan notificaciones push 8 días antes del vencimiento o basadas en etapas de vida (ej. protocolos de cachorro).
*   **Conector MCP (Model Context Protocol):** Integración directa con ChatGPT Plus y Claude para que los tutores consulten el estado de salud de sus mascotas directamente desde sus asistentes conversacionales favoritos.

---

## 🛒 Marketplace, Cuidadores y Adopciones

Una economía interna P2P operando con las más altas exigencias financieras.

*   **Marketplace Dinámico (Stripe Connect):** Permite a múltiples clínicas y vendedores listar productos. El carrito unificado procesa el pago separando instantáneamente los fondos (Platform charges) y disparando los webhooks para asentar las órdenes B2C.
*   **Cuidadores P2P con Retención Escrow:** Los tutores pueden reservar paseadores. Para proteger al usuario, el pago utiliza captura manual de Stripe (`capture_method: 'manual'`). MaskotIA retiene la comisión (15%) y libera el pago al cuidador solo cuando el servicio es marcado como completado.
*   **Adopciones Tinder-Style:** Interfaz fluida basada en *swipes*. El algoritmo cruza datos de comportamiento del animal (energía, convivencia) con el perfil del usuario para generar un `matchScore`. 
*   **Monetización de Visibilidad:** Las clínicas pueden pagar $5 USD (vía Stripe webhooks) para destacar a una mascota en adopción durante 7 días en la cima del *feed*.

---

## 💼 Modelo de Negocio (El Candado Freemium)

La arquitectura respeta el patrón `<LockedFeature>` para escalar la monetización orgánicamente mostrando las funciones opacadas en planes inferiores.

*   **Vet Solo ($0 / Gratis Permanente):** Adquisición masiva. Uso infinito de historiales, citas y 30 dictados SOAP mensuales.
*   **Clinic Pro ($29/mes):** Dictado IA ilimitado, subida de laboratorios, código QR de autenticidad en recetas, telemedicina y recordatorios push automatizados.
*   **Clinic Premium ($59-$149/mes):** Facturación electrónica automatizada (CFDI), IA conversacional para WhatsApp de la clínica, mapas de calor epidemiológicos (SaaS Data) y marca blanca (White-label).

---

## 🔐 Stack Tecnológico y Seguridad

El ecosistema corre sobre una topología *Serverless* diseñada para concurrencia masiva y privacidad estricta.

*   **Core Fullstack:** App Router de Next.js 16.2, React 19.2.4 y Tailwind CSS 4.0.
*   **Base de Datos & Auth:** Supabase (PostgreSQL). Implementación férrea de **Row Level Security (RLS)**. El acceso cruzado solo se permite a través de *Remote Procedure Calls* (RPC) para transacciones médicas atómicas.
*   **Seguridad y Accesos Privilegiados:** Middlewares con `x-internal-secret` para endpoints Server-to-Server, Autenticación TOTP (MFA) obligatoria, y roles definidos con bypass estricto mediante Service-Role de Supabase solo en entornos seguros.
*   **AI & Inferencia:** Groq-sdk integrado con modelos Llama 3.3 (70B) para procesamiento ultrarrápido y análisis multimodal (OCR) en exámenes de laboratorio.
*   **Observabilidad:** Integración profunda con Sentry para rastreo de errores en tiempo real y Leaflet/React-Simple-Maps para la visualización epidemiológica.

---

## 👤 Arquitectura y Liderazgo

**MaskotIA** es un proyecto diseñado, desarrollado, comercializado y desplegado *End-to-End* por:

**Alejandro Gutiérrez**  
*Software Architect | Solo Founder | Creador del protocolo PoHI*  
Especializado en la construcción de ecosistemas masivos, modelos de negocio asimétricos y lógica determinista en IA.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/tu-perfil-aqui/)
