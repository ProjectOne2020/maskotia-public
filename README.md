<div align="center">
  
  # 🐾 MaskotIA - Ecosistema Operativo de Salud Animal
  
  **El primer sistema operativo veterinario impulsado por IA con seguridad clínica determinista.**

  [![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
  [![React](https://img.shields.io/badge/React-19-blue?logo=react)](https://react.dev/)
  [![Supabase](https://img.shields.io/badge/Supabase-RLS_Secured-green?logo=supabase)](https://supabase.com/)
  [![Llama 3.3](https://img.shields.io/badge/AI-Llama_3.3_via_Groq-orange)](#)
  [![Stripe](https://img.shields.io/badge/Payments-Stripe_Connect-indigo?logo=stripe)](https://stripe.com/)

  <br />

  [🌐 Visitar Aplicación Web](https://app.maskotia.com) • [🏢 Portal Comercial](https://maskotia.com)

  🌐 *Read this in [English](README-en.md)*

</div>

---

## 🚀 La Visión: Más allá de un Software de Gestión

**MaskotIA** no es un CRM tradicional; es una infraestructura integral diseñada para resolver la ineficiencia operativa en clínicas veterinarias y la desconexión total con los tutores de mascotas. 

El modelo de negocio opera bajo un principio de adopción acelerada (**Estrategia Freemium B2B2C**). El costo de entrada para el veterinario independiente es cero, permitiéndonos escalar horizontalmente y construir, de forma orgánica, la base de datos de historiales clínicos y epidemiológicos animales más extensa de la región.

---

## ⚡ El Flujo Clínico (Features Core)

Nuestra arquitectura está diseñada para reducir el tiempo de fricción administrativa del veterinario de 15 minutos por consulta a menos de 60 segundos.

### 🎙️ 1. VetVoice: Dictado Clínico Privado
El veterinario elimina el teclado de la ecuación. Mediante la **API Web Speech nativa**, dicta los hallazgos mientras examina al paciente. El procesamiento de audio ocurre **estrictamente en el cliente (local)**, garantizando que ninguna grabación privada viaje a servidores externos.

### 📝 2. Estructuración SOAP Inteligente
El motor de inferencia (Llama 3.3 orquestado vía Groq para latencia <500ms) ingiere el texto crudo y lo formatea instantáneamente bajo el estándar médico universal **SOAP** (Subjetivo, Objetivo, Análisis, Plan). El sistema inyecta automáticamente variables del paciente (peso, raza, historial) en el *System Prompt* para neutralizar alucinaciones.

### 🛡️ 3. El Guardián Determinista: Seguridad Innegociable
La inteligencia artificial *no* tiene la autoridad final. Antes de emitir una prescripción, el output pasa por un motor de reglas **determinista (Hardcoded)** que audita la receta en tiempo real:
- **Cálculo de toxicidad por peso:** (Evitando errores fatales de tipeo, ej. "15kg" vs "1.5kg").
- **Interacciones medicamentosas y alergias cruzadas.**
- **Alertas genéticas:** (ej. Toxicidad en mutación MDR1).

> **Auditoría Legal:** Si el Guardián detecta un riesgo, la interfaz bloquea la emisión. El veterinario está obligado a confirmar explícitamente el riesgo y firmar una justificación inmutable en la base de datos para poder proceder.

### 🔐 4. Recetas Criptográficas y Flujo Asíncrono
Se genera un PDF de la prescripción que incluye un **Código QR Criptográfico** (firmado con HMAC-SHA256), permitiendo a farmacias auditar que la receta no ha sido alterada. En el instante de la firma, el tutor de la mascota recibe un email y una **Notificación Push (PWA)** indicando que su plan de tratamiento está listo.

---

## 🏗️ Arquitectura de Sistemas y Stack Tecnológico

La plataforma opera sobre una infraestructura *Serverless* diseñada para alta disponibilidad y protección de datos sensibles.

- **Frontend & App Core:** Construido sobre **Next.js 16 (App Router)** y **React 19**, utilizando **Tailwind CSS 4** para entregar una PWA (*Progressive Web App*) de rendimiento nativo.
- **Backend & Autenticación:** **Supabase (PostgreSQL)**. La seguridad de los historiales médicos recae en una implementación agresiva de **Row Level Security (RLS)**; un usuario solo puede acceder a la data criptográficamente vinculada a su token.
- **Transacciones Atómicas:** Se utilizan funciones RPC (*Remote Procedure Calls*) para asegurar que la generación del historial y la receta ocurran en una sola operación infalible de base de datos.
- **Flujo de Capital:** Integración profunda con **Stripe Connect Destination Charges** para enrutar los pagos directamente a las cuentas bancarias de las clínicas sin retenciones intermedias.

---

## 🐎 Estrategia de Expansión ("El Caballo de Troya")

MaskotIA está diseñado estructuralmente como un motor de adquisición masiva de usuarios:

1. **Adquisición B2B Fricción Cero:** El nivel *Vet Solo* es gratuito permanentemente.
2. **Conversión B2C Automática:** Cada nuevo paciente registrado por una clínica integra a un dueño de mascota a nuestro ecosistema B2C, creando una base de usuarios pre-verificados a un Costo de Adquisición de Cliente (CAC) de $0.
3. **Escalabilidad de Ingresos:** Monetización mediante suscripciones Pro para clínicas (gestión multi-sede, inventarios avanzados), procesamiento transaccional (pagos P2P en el ecosistema) y analítica epidemiológica anónima para la industria B2B.

---

## 👤 Arquitectura y Liderazgo

**MaskotIA** es un proyecto diseñado, desarrollado y dirigido comercialmente de forma integral (End-to-End) por:

**Alejandro Gutiérrez**  
*Software Architect | Solo Founder*  
Especializado en el diseño de infraestructuras escalables y protocolos de seguridad.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/tu-perfil-aqui/)
