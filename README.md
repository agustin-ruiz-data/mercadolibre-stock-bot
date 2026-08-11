# Bot de stock y Mercado Libre / Stock & Mercado Libre bot

> 🇪🇸 Vitrina pública de una automatización propia para un negocio de retail. Se muestra **qué hace y cómo está integrado**, sin código ni credenciales.
>
> 🇬🇧 Public showcase of a personal automation for a retail business. It shows **what it does and how it's integrated**, without code or credentials.

---

## 🤖 Qué hace / What it does

🇪🇸 Bot de Telegram que permite operar el negocio desde el teléfono, sin entrar al ERP ni iniciar sesión en Mercado Libre:

- **Consulta de stock en tiempo real** integrando **Dux ERP**, con inventario de las **4 sucursales**.
- **Gestión de Mercado Libre:** responder preguntas de clientes y ver todas las publicaciones sin iniciar sesión en la plataforma.
- **Avisos automáticos** ante nuevas preguntas de clientes.
- Reduce las consultas manuales al equipo y evita el acceso al ERP desde dispositivos móviles.

🇬🇧 Telegram bot to run the business from the phone, without opening the ERP or logging into Mercado Libre:

- **Real-time stock lookup** integrating **Dux ERP**, with inventory across **4 branches**.
- **Mercado Libre management:** answer customer questions and view all listings without logging into the platform.
- **Automatic alerts** on new customer questions.
- Cuts manual questions to the team and avoids ERP access from mobile devices.

---

## 🧩 Cómo está integrado / How it's integrated

```
Telegram  ──►  Bot  ──►  Dux ERP API        (stock de las 4 sucursales / stock across 4 branches)
                  └──►    Mercado Libre API  (publicaciones y preguntas / listings & questions)
                          └── OAuth 2.0: gestión y renovación automática de tokens / auto token renewal
```

**Stack:** Python · Telegram Bot API · Mercado Libre API · Dux ERP · OAuth 2.0 · Deploy en **Railway**

---

## 🔗 Trabajo relacionado / Related work

🇪🇸 En el mismo negocio desarrollé una integración en **Cloudflare Workers** que sincroniza el catálogo de Mercado Libre con una tienda **WooCommerce**: renovación automática de tokens (OAuth), sincronización de productos con variantes y un panel propio para aprobar las publicaciones. También un asistente con IA que atiende consultas fuera de horario (envíos, pagos, catálogo) y deriva a una persona cuando no tiene la respuesta.

🇬🇧 For the same business I also built a **Cloudflare Workers** integration that syncs the Mercado Libre catalog with a **WooCommerce** store: automatic OAuth token renewal, product sync with variants and a custom panel to approve listings. Plus an AI assistant that handles after-hours questions (shipping, payments, catalog) and hands off to a person when needed.

---

## 💡 Enfoque / Approach

🇪🇸 Definí la lógica y la arquitectura, y me apoyé en asistentes de IA para el desarrollo y la depuración. El objetivo no era escribir código desde cero, sino **resolver un problema real de operación**: que el equipo consulte stock y atienda Mercado Libre en segundos, desde el teléfono.

🇬🇧 I defined the logic and architecture and used AI assistants for development and debugging. The goal wasn't to write code from scratch but to **solve a real operational problem**: let the team check stock and handle Mercado Libre in seconds, from the phone.
