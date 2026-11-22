# GNOMO · sitio web

Páginas web de apoyo para **GNOMO** (Guía para el Neurodesarrollo mediante Misiones y Oportunidades), una aplicación de apoyo a la terapia del lenguaje para niños de 3 a 5 años, hecha en Unity y C# a pedido de la Facultad de Salud de la Universidad Santiago de Cali.

La aplicación incluye 18 actividades que registran aciertos, tiempos y errores de cada niño y generan informes de progreso para terapeutas ocupacionales y fonoaudiólogos. Su código fuente es privado mientras avanza el registro de software.

Este repositorio contiene la parte web que la acompaña:

| Archivo | Qué hace |
|---|---|
| `gnomo-web/index.html` | Página de presentación de GNOMO |
| `gnomo-web/reset-password.html` | Restablecimiento de contraseña de los terapeutas con Supabase Auth |
| `gnomo-web/vercel.json` | Reescritura de `/reset-password` para el despliegue en Vercel |

HTML y JavaScript sin framework, sobre Supabase Auth, desplegado en Vercel.

---

Proyecto del semillero de investigación COMBA I+D (USC). Diseño de la arquitectura y lógica de la aplicación: [Diego Andrés Rodríguez Martínez](https://github.com/D13GO007).
