# Hola, soy BenjajaDev

Desarrollo aplicaciones web y móviles completas: interfaz, servidor, base de datos y despliegue. Me interesan sobre todo los proyectos con impacto social y la accesibilidad.

El código de la mayoría de estos proyectos es privado. Aquí explico qué hace cada uno, cómo está construido y qué hice yo en los que son compartidos.

## Proyectos destacados

### SIGNAL · Orientación en interiores para personas ciegas o con baja visión

Una app Android detecta beacons Bluetooth en un recinto y dice en voz alta dónde está la persona, incluso sin internet. El equipo del proyecto administra los mensajes y el sitio web desde un panel propio.

- **Accesibilidad:** compatible con TalkBack; el sitio y el panel se prueban contra WCAG 2.1 AA.
- **Panel:** roles, revisión antes de publicar, bitácora y respaldos.
- **Tecnologías:** Kotlin, Jetpack Compose, React, TypeScript, Express, Prisma, PostgreSQL y Cloudflare Pages.
- **Estado:** sitio en producción en [www.proyectosignal.cl](https://www.proyectosignal.cl); la app está en pruebas con beacons reales.

### SeñaPlay · Practicar Lengua de Señas Chilena jugando

App móvil con niveles, diccionario, juegos y práctica con la cámara, donde una inteligencia artificial reconoce las señas. Incluye un portal web para administrar el contenido. Nació como OratioLingo, un proyecto universitario en equipo.

- **Sin conexión:** los niveles y el diccionario funcionan sin internet.
- **IA propia:** modelos entrenados para letras del alfabeto y para un primer grupo de señas con movimiento.
- **Tecnologías:** React Native, Expo, React, TypeScript, Supabase, Python, FastAPI, MediaPipe y PyTorch.
- **Estado:** en desarrollo, sitio en producción albergado en [www.senaplay.pages.dev](https://senaplay.pages.dev/); La aplicación móvil aún no está disponible para su uso.

### Consultoría Colbún · Product Owner

Proyecto de consultoría en equipo en torno a un chatbot móvil.

- **Mi rol:** asumí el rol de **Product Owner** bajo metodología **Scrum**.
- **Tecnología:** Flutter.

### Sistema a medida para una cafetería - Bigger Ágil

Sistema a medida para el local: el pedido se toma por mesa y aparece al instante en la cocina.

- **Funciones:** carta digital con QR, bodega, compras, cierre de caja, reportes e impresión en impresora térmica.
- **Instalación local:** funciona en la red del local, con un instalador para Windows.
- **Tecnologías:** React, TypeScript, Express, SQLite, Drizzle y eventos en tiempo real (SSE).
- **Estado:** en desarrollo, como proyecto universitario de innovación social.

### Punto Neutro · Sitio periodístico transmedia

Sitio sobre neutralidad corporal con perspectiva de género, hecho para un proyecto de título de Periodismo. Reúne entrevistas, pódcast, glosario interactivo y un buzón comunitario con moderación.

- **Panel:** todas las secciones se editan sin tocar código, con roles e historial de cambios.
- **Tecnologías:** React, TypeScript, Express, Prisma y PostgreSQL.
- **Estado:** En producción albergado en: [www.tupuntoneutro.pages.dev](https://tupuntoneutro.pages.dev/)

### SIGA-TI · Gestión de solicitudes de soporte

Prototipo con datos ficticios para registrar, asignar y seguir solicitudes de TI, con cuatro roles, plazos de atención e indicadores.

- **Tecnologías:** React, TypeScript, Express, Prisma, PostgreSQL y OpenAPI.
- **Estado:** prototipo terminado, con pruebas automáticas y revisión de seguridad documentada.

## Proyectos en equipo

### Ecosistema de apps de reciclaje

Tres apps móviles conectadas: los hogares piden el retiro de su reciclaje, los repartidores lo recogen y la empresa administra solicitudes, materiales y centros de acopio.

- **Mi aporte:** código de verificación de los retiros, mapa y rutas del repartidor, centros de acopio con su catálogo, evidencia con fotos y manejo de sesión.
- **Tecnologías:** React Native, Expo, Express y MySQL.

### Tienda en línea autoadministrable

Plataforma de catálogo y comercio electrónico con panel de administración, chat con asistente y arquitectura de microservicios.

- **Mi aporte:** interfaz de pago con verificación previa, despacho a domicilio con mapa, reseñas de productos con moderación, descuentos y secciones editables del panel.
- **Tecnologías:** Next.js, TypeScript, PostgreSQL, Prisma, NATS y Docker.

### Gestión escolar inclusiva

Sistema para equipos de integración escolar que elabora Planes de Adecuación Curricular Individual (PACI) y organiza los apoyos de cada estudiante.

- **Mi aporte:** asistencia con inteligencia artificial para completar el plan y sus objetivos de aprendizaje, y horario de apoyo.
- **Tecnologías:** React, PHP y modelos de IA mediante OpenRouter.

### Carta digital para un restaurante

Maqueta funcional con carta por QR de mesa, pedido, programa de puntos y panel de administración, con datos de ejemplo.

- **Mi aporte:** rediseño visual completo, mascota animada, arrastre de platos a la bandeja y pruebas de contraste.
- **Tecnologías:** React, TypeScript y Tailwind CSS.

## Otros proyectos

| Proyecto                      | Qué hace                                                                         | Tecnologías                               |
| ----------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------- |
| DockHotel Manager (en equipo) | Gestión de hoteles, reservas y pagos, con los datos de cada hotel aislados       | React, Express, PostgreSQL, Redis, Docker |
| Hotel Duerme Bien (en equipo) | Proyecto de Ingeniería de Software: usuarios, habitaciones, clientes y reservas  | React, Express, MySQL                     |
| Red social (en equipo)        | Taller universitario: publicaciones, muro y perfiles                             | Flutter, Firebase                         |
| PyTor (en equipo)             | Tutor que extrae contenido de libros de programación en PDF y responde preguntas | Python, scikit-learn, Transformers        |
| Catálogo con microservicios   | Práctica de contenedores con API, base de datos y proxy inverso                  | Docker, Node.js, PostgreSQL, Nginx        |
| Inicio de sesión con Firebase | Práctica de autenticación en Android                                             | Kotlin, Firebase                          |
| claude-skills                 | Instalador que copia skills de Claude Code en cada proyecto, fijadas por versión | Bash                                      |

## Cómo trabajo

- Pruebas automáticas y accesibilidad desde el inicio en los proyectos principales.
- Trabajo en equipo con Scrum, también como Product Owner.
- Documentación de la arquitectura y del despliegue junto al código.
- En los proyectos recientes desarrollo con asistencia de IA (Claude Code) para automatizar procesos con agentes.
