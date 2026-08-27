# Log de revisión de la wiki

Revisión de los archivos en `tmp/wiki/` contra el estado actual del repositorio (`genis-dev`), para verificar que la información técnica sea correcta. Fecha: 2026-08-27.

## Cambios realizados

### 1. `Arquitectura-del-software.md` — Versión de PostgreSQL

**Antes:** "PostgreSQL 9.6"
**Ahora:** "PostgreSQL 14"

**Por qué:** El entorno de desarrollo actual (`utils/docker/docker-compose.yml`) levanta el contenedor de Postgres con la imagen `postgres:14.9`. La cifra "9.6" ya no refleja la versión en uso; incluso el `README.md` del repo (línea 33) menciona "PostgreSQL 9.4.4" como requisito histórico, más viejo aún. Se actualizó a la versión que efectivamente corre en el stack (`14`), que es la fuente más confiable disponible en el repo. Cambio aplicado en dos lugares: la tabla de "Stack Tecnológico" y el encabezado de la sección 3.1.

### 2. `Arquitectura-del-software.md` — Requerimientos de Hardware

**Antes:**
- Mínimo: Intel Xeon 2GHz doble núcleo, 3GB RAM (mínimo) / 12GB (recomendado), 32GB (SO) + 250GB (datos), Fast Ethernet.
- Recomendado: Intel Core i5 / Xeon E3-1200 v3 @ 3.4GHz (4 núcleos), 12GB RAM, 1-5TB en RAID 5, Gigabit Ethernet.

**Ahora:** (alineado con `README.md`, sección "Requerimientos de Hardware")
- Procesador: mínimo 64 bits quad-core a 3GHz (i5/i7/Xeon E/AMD equivalente); recomendado 8+ núcleos.
- RAM: mínimo requerido 8GB; mínimo recomendado 16GB.
- Almacenamiento: 64GB SSD (SO) + 500GB (datos).
- Conectividad: Gigabit Ethernet o superior.

**Por qué:** El `README.md` del repo (raíz, sección "Requerimientos de Hardware") es la fuente de verdad más reciente y sus cifras son sustancialmente distintas (más exigentes) que las de la wiki: RAM mínima pasó de 3GB a 8GB, almacenamiento de SO de 32GB a 64GB, datos de 250GB a 500GB, y ya no se menciona RAID 5 ni puerto USB para backups. Se reemplazó la sección completa por los valores actuales del README para evitar que se subestimen los requisitos de instalación.

## Verificaciones realizadas sin cambios (información confirmada correcta)

- **Play Framework 2.3.x / Scala 2.11.11 / Java 8**: confirmado en `project/plugins.sbt` y `build.sbt`.
- **Apache Spark para matching sobre MongoDB**: confirmado en `build.sbt` (Spark 2.1.1) y en `app/pedigree/PedigreeSparkMatcher.scala`.
- **Colecciones Mongo** (`profiles`, `matches`, `electropherograms`, `scenarios`, `pedigrees`, `pedigreeMatches`): confirmadas por grep en `app/`.
- **MongoDB 3.4**: confirmado en `utils/docker/docker-compose.yml` (`mongo:3.4.20`), consistente con la wiki.
- **Puertos LDAP 389/636** (wiki, contexto de instalación/producción) vs. **1389/1636** (entorno de desarrollo local, ver `application-dev.conf`, `conf/storage.conf` y `docker-compose.yml`): no es un error — son dos contextos distintos (`application-dev-template.conf` usa 389, el override local usa 1389 para no chocar con un LDAP del sistema). No se modificó.
- **HTTPS puerto 9443**: confirmado como opción real de despliegue directo de Play (`-Dhttps.port=9443`, ver `README.md`, `README_EN.md`, `utils/docker/README.md`, `scripts/old/automaticDeploy.sh`), independiente del proxy nginx en el puerto 443 estándar. No se modificó.
- **Licencia AGPL-3.0**: confirmada contra el archivo `LICENSE` del repo.
- **Link a licencia apuntando a `fundacion-sadosky/genis`** (no `genis-dev`): correcto — `genis` es el repositorio público/canónico referenciado también desde el propio `README.md` (enlaces a manuales), mientras que `genis-dev` es el checkout de desarrollo local.

## No verificable desde el repo (se dejó sin cambios)

- Detalles institucionales/legales (acuerdo con BFA - Blockchain Federal Argentina, hardening de SO en Debian 9.4 Stretch, aplicaciones TOTP compatibles): no hay evidencia en el código que los confirme o contradiga; probablemente provienen de documentación externa (manual de instalación en PDF) no incluida en este repo.

---

## Páginas nuevas generadas (según `_Sidebar.md`)

Se recibieron 7 PDFs de referencia (`tmp/wiki/*.pdf`): Manual de Usuario (`manual.pdf`, ES, v5.1.13, 299p; `GENis.-.User.Manual.pdf`, EN, 94p), Manual de Instalación (`instalacion.pdf`, ES, 62p; `GENis.-.Installation.Procedure.pdf`, EN, 59p), y tres papers científicos (`Paper.FSI.GENis.2020.pdf` — Chernomoretz et al., FSI:Reports 2020; `The.missing.person.problem...pdf` — Marsico et al., FSI:Genetics 2024; `3653291.pdf` — Sibilla et al., Communications of the ACM 2024). Se generaron las 10 páginas que faltaban en `_Sidebar.md` y no existían aún en `tmp/wiki/`:

1. **`Manual-de-Usuario-Administrador.md`** — índice/resumen de las 28 secciones y 5 anexos del Manual de Usuario oficial, con links a los PDF publicados en el repo `fundacion-sadosky/genis` (ya referenciados por el propio `README.md`). Contenido real, no placeholder.
2. **`Tests-y-validaciones.md`** — combina hechos verificables del repo (124 archivos de test en `test/`, `ScoverageKeys.minimumCoverage := 80` en `build.sbt`, `sbt scalastyle`) con el estudio de validación estadística de los 330 perfiles simulados del paper FSI 2020 y la validación del motor de parentesco MPI del paper de teoría de la información (paquete `forensIT`). Contenido real.
3. **`Estándares-y-mejores-prácticas.md`** — estándares citados explícitamente en el Anexo V del manual (ISO/IEC 27001, OWASP ASVS, AGPL-3.0) y en la introducción del manual (ISFG, ENFSI, INTERPOL, NRC II, DPGA, DIA). Contenido real.
4. **`Instalación-del-software.md`** — resume el procedimiento oficial de instalación (Debian, LDAP, Java 8, PostgreSQL, MongoDB, RAID, hardening) y agrega, aparte, cómo difiere el entorno de desarrollo actual del repo (`docker-compose.yml`: Postgres 14.9, Mongo 3.4.20, OpenLDAP 2.6) para no mezclar la guía oficial de 2020/2023 con el estado actual del repo. Contenido real.
5. **`Gobernanza.md`** y **`Cooperación-institucional.md`** — construidas casi enteramente a partir del paper de *Communications of the ACM* (origen 2014, +100 expertos, adopción en Argentina/México/Rep. Dominicana, comparación con CODIS, ODS 16 de la ONU) y del paper FSI 2020 (contexto federal argentino). Contenido real.
6. **`Código-de-conducta.md`** — no existe un código de conducta formal en el material de referencia; se documentaron las consideraciones éticas explícitas del paper CACM (consulta al Comité Nacional de Bioética, ADN no codificante, límites de la evidencia genética) y se dejaron los campos sin dato como `[completar]` (canal de reporte, reglas de participación, resolución de conflictos).
7. **`Modelos-de-soporte.md`** — sin documento comercial de soporte disponible; se usó el compromiso de mantenimiento y divulgación responsable del Anexo V del manual, y se dejó una tabla de niveles/canales con campos `[completar]`.
8. **`Preguntas-frecuentes.md`** — FAQ real construida a partir de casos concretos del manual (2FA/OTP, blanqueo de contraseña, códigos de error E01xx–E08xx del Anexo IV, requisitos de instalación sin Internet).
9. **`Modelo-de-SLA.md`** — no hay ningún SLA documentado en el material disponible; se dejó la tabla de términos (disponibilidad, tiempos de respuesta, ventanas de mantenimiento, penalidades) con campos `[completar]`.

**Convención para datos faltantes:** en vez de notas explicando la ausencia de fuente, los datos no disponibles se marcan inline como `[completar]` dentro de la tabla o el texto correspondiente.

**Nombres de archivo:** el sidebar usa `[[Manual de Usuario / Administrador]]`, que contiene una barra `/` no apta para un nombre de archivo plano; se usó `Manual-de-Usuario-Administrador.md` (sin la barra) siguiendo la convención dash-separada del resto de los archivos existentes.
