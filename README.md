# Shan Ghai — rediseño de la web del restaurante
 
> **Estado: en pausa.** Hay una propuesta de diseño final funcional (carta + pedido + reserva por WhatsApp), pero **no está conectada a un negocio real** y faltan datos del restaurante para publicarla.
> Última actualización de este documento: 2026-12-08.
 
## 1. Contexto
 
- **Cliente:** Shan Ghai, restaurante de comida asiática (sushi, wok, ramen, mariscos) en Saravena, Arauca.
- **Punto de partida:** la web actual (`shangaiwok.com`, hecha por "parcecode") tiene el dominio mal escrito y una carta confusa. El dominio correcto, `shanghaiwok.com`, estaba a la venta en GoDaddy por USD 1.499 (dato de octubre 2026; verificar).
- **Encargo original:** 2–3 propuestas de diseño para presentar, con menú simple: categorías arriba y carta/carrusel debajo. Después se ajustaría pedidos/contacto, idealmente conectado a WordPress para ver pedidos en un equipo de cocina.
- **Material real usado:** foto de la fachada (puerta roja laqueada, ventanas doradas, farol) y los horarios reales del local.
 
## 2. Qué existe hoy
 
Todo son archivos HTML estáticos y autocontenidos (CSS y JS inline, sin dependencias de build).
 
| Archivo | Qué es | Estado |
|---|---|---|
| `a-laca.html`, `b-washi.html`, `c-izakaya.html` | Primera ronda de mockups | Descartados: "muy bodrio", assets básicos |
| `v2-a-tablero.html` | Laca roja, tablero numerado → WhatsApp | Referencia |
| `v2-b-biombo.html` | Biombo oscuro granate/dorado con acordeón | Referencia (se pidió cambiarlo a blanco/rojo) |
| `v2-c-faroles.html` | Tema nocturno, 4 faroles como categorías | Referencia |
| **`v3-b-minimal.html`** | **Propuesta final**: blanco/rojo, casi solo un menú | **Versión activa** |
| `fachada-crop.jpg` | Foto de fachada recortada (897×830) | Requerida por el v3 (ruta relativa) |
| `fachada.png` | Captura original | Solo la usan los v1 |
 
Los v2 y el v3 pasaron pruebas de errores de consola y desbordes horizontales entre 390 y 1440 px.
 
### Funcionalidad de `v3-b-minimal.html`
 
- **Cabecera mínima:** solo el nombre. Sin navegación, sin botón de pedir, sin caracteres chinos (se pidió explícitamente).
- **Hero:** título, una línea de descripción y banner con la foto de la fachada.
- **Franja de reserva** bajo el banner ("¿Cumpleaños, evento o grupo?"). Está arriba a propósito: las reservas de eventos son lo más rentable. Es el único acceso a la reserva.
- **Carta en acordeón** con 5 categorías: Sushi Bar, Wok, Ramen, Mariscos y Bebidas.
  - Escritorio: paneles verticales tipo biombo. Móvil: acordeón apilado.
  - Platos: desplegable por plato con espacio para foto real (4.º elemento del array de datos), descripción y selector de cantidad.
  - Bebidas: filas compactas con "Añadir" de un toque, agrupadas (Personales, Limonadas y jugos, Sodas, Botellas, Jarras, Japonesas).
- **Carrito** solo de texto (barra inferior → diálogo `<dialog>`), persistido en `localStorage` (`shanghai-pedido-v1`; datos del cliente en `shanghai-cliente-v1`).
  - Modo Domicilio / Recoger, nombre, dirección (solo domicilio), forma de pago y notas.
  - Envía el pedido como mensaje de WhatsApp (`wa.me`) con el detalle y el subtotal.
- **Horarios reales**, compactos y agrupados por días iguales, con estado "Abierto ahora / Cerrado ahora" calculado en zona `America/Bogota`.
- **Reserva** (diálogo): chips de día (14 días), hora cada 30 min según el horario de ese día, personas (1–12), nombre, ocasión opcional (Cumpleaños / Evento / Reunión / Otra) y notas. Valida días cerrados, cierre temprano y la hora ya pasada de hoy. Envía un mensaje de WhatsApp.
 
### Horario codificado (`HORARIO`)
 
| Días | Franjas |
|---|---|
| Lunes | 10:30–15:00 y 17:00–20:30 |
| Martes, jueves, viernes | 10:30–15:00 y 17:00–21:30 |
| Miércoles | Cerrado |
| Sábado, domingo | 10:30–15:30 y 17:00–21:30 |
 
## 3. Lo que NO está resuelto (bloqueos para publicar)
 
1. **Número de WhatsApp:** la constante `WA` vale `57XXXXXXXXXX` (placeholder). Sin cambiarla, ningún pedido ni reserva llega a nadie.
2. **Carta real:** solo las **Bebidas** son la carta real del restaurante. Platos y precios de Sushi Bar, Wok, Ramen y Mariscos son de ejemplo (hay un comentario en el código que lo marca).
3. **Fotos de platos:** los espacios están vacíos (marco punteado con cámara).
4. **Reglas de reserva sin confirmar** (`LAST_MIN=60`, `LEAD_MIN=60`, `SHOW_DAYS=14`, `MAX_PAX=12`): último turno 60 min antes de cerrar, anticipación mínima de 1 h, horizonte de 14 días y tope de 12 personas. Para eventos grandes el tope probablemente se queda corto.
5. **Pago y domicilio:** formas de pago (Efectivo / Transferencia / Nequi) sin confirmar. El costo de domicilio por zona no está definido; hoy el mensaje dice "domicilio aparte".
6. **Detalles de la carta a validar:** cervezas personales a $4.000 (parece bajo), "Ginger" personal vs "Ginger Ale" 1.5 L (¿mismo producto?), y "Coca-Cola L / 1 L" interpretado como 1 L.
7. **Festivos y horarios especiales:** no contemplados.
8. **Despliegue:** se dejó la carpeta lista (`index.html` = `v3-b-minimal.html` renombrado, más `fachada-crop.jpg`) para Vercel o equivalente, pero **no se confirmó que se haya publicado**. Alternativas gratis sugeridas: Netlify Drop, Cloudflare Pages, GitHub Pages.
 
## 4. Deuda técnica y de diseño
 
- **Pipeline de build perdido:** los HTML se generaban con un script Python (`src/build.py`) que inyectaba un sprite SVG y patrones data-URI en plantillas `*.tpl.html`. Esa carpeta `src/` ya no existe; solo quedan los HTML finales (que contienen todo inlined). Para seguir, editar directamente `v3-b-minimal.html` o reconstruir una plantilla a partir de él.
- **Fuentes por Google Fonts** (Instrument Sans): requiere red; no hay respaldo local.
- **Formas de pastilla:** los botones (`.btn`, `.dadd`, `.send`) y chips usan esquinas muy redondeadas (`border-radius: 999px` en varios). Si se quiere un look menos genérico, es lo primero a revisar.
- **Sin backend:** todo el estado vive en el navegador. No hay registro de pedidos ni de reservas; si WhatsApp falla, el dato se pierde.
- **Accesibilidad básica hecha** (`<dialog>` nativo con foco atrapado y Esc, roles en grupos de radios), pero sin auditoría formal.
 
## 5. Cómo retomarlo
 
1. Abrir `v3-b-minimal.html` en el navegador (con `fachada-crop.jpg` al lado).
2. Cambiar `WA`, el menú (array de categorías) y `HORARIO`/constantes de reserva.
3. Renombrar a `index.html` y subir la carpeta a cualquier hosting estático.
 
## 6. Giros posibles para aprovecharlo
 
Ordenados por esfuerzo creciente.
 
1. **Plantilla reutilizable "carta + pedido/reserva por WhatsApp".** Separar los datos (nombre, WhatsApp, horario, menú, colores) en un único `config.json` y generar la página desde ahí. Con eso se vende a otros restaurantes pequeños de la zona como producto repetible (encaja como oferta de una línea de servicios web). Esfuerzo: bajo-medio. Es el giro con mejor relación valor/costo porque casi todo el front ya está hecho.
2. **Fase 2 original: registrar pedidos y reservas.** Guardar cada pedido/reserva antes de abrir WhatsApp y mostrarlos en un panel protegido para una tablet de cocina. Los puntos de enganche ya están marcados con `TODO (fase 2)` en el código. Dos caminos: WordPress (endpoint REST + tipo de contenido "Pedido", como se pidió al inicio) o un servicio propio pequeño. Esfuerzo: medio.
3. **Pieza de portafolio backend.** Si se hace el punto 2 con API propia, autenticación del panel, notificaciones en tiempo real y despliegue documentado, el proyecto pasa de "landing bonita" a caso de estudio full-stack con un cliente real. Esfuerzo: medio-alto.
4. **Pedidos en línea completos** (WooCommerce o similar con pasarela colombiana). Solo si el cliente lo pide explícitamente; añade pagos, impuestos y soporte.
 
## 7. Preguntas pendientes para el restaurante
 
- Número de WhatsApp oficial y quién atiende los mensajes.
- Carta completa con precios y fotos reales.
- Formas de pago aceptadas y política de domicilio (zonas, costo, mínimo).
- Reglas de reserva: anticipación, tope de personas, eventos grandes, anticipos.
- Horarios en festivos.
- Quién paga el dominio y si quieren recuperar `shanghaiwok.com` o quedarse con otro.
 
