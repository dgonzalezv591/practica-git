# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Sobre el usuario

- Ingeniero civil estructural y docente de asignaturas de ingeniería: Mecánica de Suelos, Análisis Estructural, Taller de Estructuras, Administración y Logística de Obras, Diseño en Hormigón y Acero, entre otras.
- Tareas semanales como docente:
  - Preparar clases de sus asignaturas.
  - Preparar evaluaciones junto con su retroalimentación.
  - Corregir evaluaciones.
- Tareas semanales como ingeniero:
  - Cálculo de vigas, redacción de memorias de cálculo y revisión de planos.
  - Estudio de propuestas con software.
  - Cubicaciones.
  - Programación de obras.
  - Visitas a obra y redacción de informes.
- Normas de diseño habituales: normas chilenas (NCh, por ejemplo NCh430, NCh433, NCh1537) y ACI 318. Al calcular o revisar, cita la norma y el artículo que se aplica.
- Unidades del sistema métrico (cm, m, kN, MPa), como en `notas.txt`.

## Qué es este repositorio

Comenzó como repositorio de práctica de Git ("Proyecto de práctica Git"). El objetivo a futuro es usarlo para automatizar tareas repetitivas del trabajo estructural: scripts o planillas para cálculo de vigas, generación de memorias de cálculo y apoyo a la revisión de planos.

Por ahora no tiene código, sistema de compilación, dependencias ni pruebas, así que no hay comandos de build, lint o test. Cuando se agreguen scripts, documenta aquí cómo ejecutarlos.

## Contenido

- `notas.txt`: notas en texto plano con las secciones de vigas de hormigón armado, una por línea, con el formato `Viga <id>: <ancho> x <alto> cm` (por ejemplo `Viga V2: 30 x 60 cm`). Es la fuente de datos natural para los primeros scripts de cálculo de vigas.

## Convenciones

- El contenido y los mensajes de commit van en español, cortos y en imperativo (por ejemplo `Agregar viga V2`).
- `notas.txt` no tiene salto de línea final. Mantén el formato de línea existente al agregar vigas.
