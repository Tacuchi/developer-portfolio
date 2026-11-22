---
status: accepted
date: 2026-11-19
---

# Inicio en una sola página con panel fijo y subpáginas a todo el ancho

Motivo dado por la persona el 2026-11-19, en la spec 015 y el plan 010 del proyecto; confirmado el 2026-11-22.

## Contexto y problema

Personas no técnicas que vieron el sitio no supieron qué hacer ni entendieron los proyectos.
El principio del sitio pasó de «los proyectos primero» a «la persona primero, en lenguaje simple; los proyectos como prueba».

## Opciones consideradas

- Mantener la franja superior con la navegación entre páginas.
- Una luz que sigue al cursor, como en otro portafolio conocido.
- Un inicio de una sola página junto a un panel fijo, y subpáginas a todo el ancho.

## Resultado de la decisión

Opción elegida: inicio de una sola página con panel fijo; las subpáginas ocupan todo el ancho.
El panel reúne quién es, una frase simple, el menú de secciones, los perfiles, el CV, el correo y el tema.
Las subpáginas se veían apretadas en la columna del panel, y la persona pidió páginas completas.
La luz que sigue al cursor se descartó: se sentía como una copia.

### Consecuencias

- El inicio recorre Sobre mí, Experiencia, Proyectos y Contacto; cada destacado lleva una línea en lenguaje simple.
- Las subpáginas llevan arriba la barra para volver y abajo el pie con los enlaces.
- El selector de tema se hidrata al cargar en el inicio y, en las subpáginas, cuando el pie se hace visible.
- El fondo anima solo `transform`: un cambio de tono sobre toda la página repintaba demasiado en un celular.
