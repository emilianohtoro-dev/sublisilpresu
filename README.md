<div align="center">
  <img src="./icon-192.png" alt="SubliSil Logo" width="88" height="88" />
  <h1>SubliSil — Presupuestador &amp; Calculadora de Costos</h1>
  <p>
    <strong>Cotizá pedidos de Sublimación y DTF en segundos, controlá tu margen real de ganancia y enviá presupuestos listos por WhatsApp desde el celular o la PC.</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/PWA-Instalable_en_Celular-06b6d4?style=for-the-badge" alt="PWA Instalable" />
    <img src="https://img.shields.io/badge/Offline-100%25_LocalStorage-ec4899?style=for-the-badge" alt="Funciona sin conexión" />
    <img src="https://img.shields.io/badge/WhatsApp-Envío_en_1_Clic-10b981?style=for-the-badge" alt="WhatsApp 1 clic" />
    <img src="https://img.shields.io/badge/Zero_Backend-HTML_%2B_Tailwind-0f172a?style=for-the-badge" alt="Zero Backend" />
  </p>
</div>

---

## ¿Qué es SubliSil?

**SubliSil** es una aplicación web progresiva (**PWA**) pensada específicamente para emprendimientos y talleres de **Sublimación, DTF y artículos personalizados**.

Olvidate de hacer cuentas a mano, perder margen por no sumar packaging o tardar 15 minutos en redactar un presupuesto. Con SubliSil armás la cotización con botones táctiles, ves tu **costo de producción y ganancia neta en tiempo real**, y generás un mensaje profesional listo para copiar o abrir directo en **WhatsApp**.

---

## Vistas reales de la aplicación

### 1. Presupuestador Inteligente + Mensaje WhatsApp en vivo
Armá pedidos combinando **combos promocionales** y **productos individuales**, ajustá márgenes al instante y visualizá el resumen financiero junto con el mensaje formateado para el cliente.

![Vista Desktop del Presupuestador SubliSil](./screenshots/presupuestador-desktop.png)

### 2. Gestión de Catálogo y Combos en tiempo real
Editá precios de costo, porcentajes de ganancia y armá tus propios **packs/combos** con o sin descuento automático. Todos los cambios se guardan automáticamente en tu dispositivo.

![Vista de Catálogo y Creación de Combos](./screenshots/catalogo-desktop.png)

### 3. Experiencia Móvil & Barra Flotante Rápida
Diseñada para usar con una sola mano desde el celular: incluye barra inferior fija con el total actualizado y acceso directo para **ver el resumen** o **copiar el mensaje de WhatsApp** sin desplazarte.

<p align="center">
  <img src="./screenshots/movil-app.png" alt="Vista Móvil SubliSil" width="320" />
</p>

---

## Características principales

- **Cotizador rápido (+ / -):** Sumá combos y productos individuales con controles táctiles grandes y buscador instantáneo.
- **Análisis interno de rentabilidad:** Calculá automáticamente **Costo de Producción**, **Ganancia Neta estimada ($)** y **% de Margen real** (invisible para el cliente en el mensaje final).
- **Márgenes flexibles:** Ajustá la ganancia (%) producto por producto o aplicá un porcentaje global a todo el pedido en un clic.
- **Combos con descuento automático:** Configurá packs listos (ej. *Combo Jardín*, *Vuelta al Cole*, *Egresados*) con descuento porcentual o precio lista.
- **Extras y Seña sugerida:** Sumá costos de packaging/diseño, envío/cadetería, descuentos especiales y cálculo automático de seña (30%, 50%, 60% o 100%).
- **Mensaje listo para WhatsApp:** Generación automática con emojis, detalle ítem por ítem, validez del presupuesto y datos de contacto, con botón de **Copiar** y enlace directo a `wa.me`.
- **Historial de Presupuestos:** Guardá hasta 30 cotizaciones recientes para volver a copiarlas o cargarlas y editarlas cuando un cliente confirma o pide cambios.
- **Instalable en Android e iPhone (PWA):** Funciona como una app nativa con ícono propio en tu pantalla de inicio y soporte **offline** mediante Service Worker.
- **Exportación Standalone (`.html`):** Desde la pestaña *Catálogo* podés descargar una copia `.html` autocontenida con tus productos y precios actuales como respaldo.

---

## Cómo usarla o instalarla en tu celular

### Opción A — Instalar como App desde la web (Recomendado)
1. Abrí el sitio desplegado en **Chrome** (Android) o **Safari** (iPhone/iPad).
2. En **Android**, tocá el botón **Instalar App** en la barra superior (o el menú `⋮` → *Instalar aplicación*).
3. En **iPhone**, tocá el botón **Compartir** → *Agregar a inicio*.
4. ¡Listo! Ya queda instalada con el ícono de **SubliSil** y sin barras del navegador.

### Opción B — Correrla en local o desplegar tu propia copia
No requiere Node.js, compilación ni base de datos:

```bash
git clone https://github.com/emilianohtoro-dev/sublisilpresu.git
cd sublisilpresu
```

Podés desplegar la carpeta directamente en **Netlify**, **Vercel** o **GitHub Pages**, o abrirla localmente con cualquier servidor estático:

```bash
python -m http.server 8080
```

---

## Estructura del proyecto

```text
sublisilpresu/
├── index.html          # Aplicación completa (Presupuestador, Catálogo, Historial y lógica PWA)
├── manifest.json       # Manifiesto PWA (nombre, íconos, colores y modo standalone)
├── sw.js               # Service Worker para instalación móvil y funcionamiento offline
├── icon-192.png        # Ícono de la app (192x192)
├── icon-512.png        # Ícono de la app / splash screen (512x512)
└── screenshots/        # Capturas reales de la aplicación
```

---

<div align="center">
  <sub>Hecho para potenciar presupuestos rápidos y rentables en <strong>SubliSil</strong>.</sub>
</div>
