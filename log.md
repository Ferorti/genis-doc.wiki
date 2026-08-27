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
