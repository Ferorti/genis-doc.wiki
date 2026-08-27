Esta página resume el contenido del **Manual de Usuario de GENis** (v5.1.13, junio 2026, Fundación Sadosky — 299 páginas) y sirve como índice de navegación rápida. Para el detalle operativo completo (capturas de pantalla, paso a paso), consultar el manual completo:

📄 [Manual de Usuario de GENis (PDF)](https://github.com/fundacion-sadosky/genis/files/9739748/manual.pdf)
📄 [GENis Software – User Manual (English)](https://github.com/fundacion-sadosky/genis/files/9739748/manual.pdf)

---

## 🔐 0. Declaración de principios

El manual se abre con los mismos cuatro pilares de diseño del sistema (Transparencia, Colaboración, Seguridad por diseño, Software libre/abierto) descriptos en [[Visión general]] y en [[Gobernanza]]. El desarrollo siguió además el **Estándar de Bienes Públicos Digitales** (Digital Public Goods Alliance) y los **Principios de Desarrollo Digital** (Digital Impact Alliance).

## 👤 2. Cuentas de usuario

- **Autenticación de doble factor (2FA)** obligatoria: usuario/contraseña + OTP de 6 dígitos (Google Authenticator o FreeOTP), regenerado cada 30 segundos. Requiere que el reloj del dispositivo esté sincronizado (NTP).
- **Solicitud de cuenta**: el usuario completa un formulario; el sistema sugiere nombres de usuario alternativos y vincula el dispositivo mediante escaneo del código QR/clave del OTP.
- **Activación**: un administrador con permisos revisa la solicitud, puede editar los roles propuestos y cambia el estado del usuario a *Activo*.
- **Blanqueo de contraseña**: requiere que un administrador ponga al usuario en estado *Pendiente de reset*; solo entonces el propio usuario puede regenerar su clave desde "Olvidé mi contraseña/TOTP".
- **Bloqueo y desactivación** de cuentas administradas por rol.

## 🧑‍⚖️ 3. Roles

Alta, baja y modificación de roles, y asignación granular de permisos por funcionalidad. Por defecto el sistema solo trae el rol *Administrador*; el resto (Auditor, Técnico, Administrativo, etc.) se define según la institución.

## 🏛️ 4–11. Catálogos institucionales y forenses

| Módulo | Contenido |
|---|---|
| **Laboratorios** | Alta y administración de laboratorios intervinientes |
| **Genetistas** | Registro de responsables técnicos |
| **Tipos de materiales biológicos** | Catálogo configurable |
| **Categorías** | Definición de categorías/subcategorías, grupos forenses, reglas de búsqueda por categoría — con restricciones especiales en MPI/DVI (categorías predefinidas no eliminables) |
| **Kits** | Kits de análisis genético (paneles STR) |
| **Marcadores** | Alta/edición de marcadores (loci), valores alélicos fuera de escala, microvariantes |
| **Bases de datos de frecuencias** | CRUD de tablas de frecuencias alélicas poblacionales; selección del esquema de cálculo de genotipo (NRC II recomendación 4.1 o 4.10) y de los coeficientes de parentesco a utilizar |
| **Mitocondrial** | Formato de carga específico y reglas de match para ADN mitocondrial |

## 🧬 12–13. Alta y baja de perfiles

- Carga de análisis **autosómico** y **mitocondrial**, con soporte de **doble carga ciega** (dos operadores cargan el mismo dato de forma independiente para minimizar errores de tipeo).
- **Carga masiva** desde archivos exportados de GeneMapper / GeneMapper ID-X.
- **Flujo de aprobación en dos niveles** antes del alta efectiva del perfil, con posibilidad de rechazo y registro de los motivos de error más frecuentes que impiden la aceptación de un análisis.
- Asociación y **etiquetado de evidencias** vinculadas a víctimas.
- **Baja de perfiles**, con reglas sobre fecha de caducidad y validaciones previas (perfil no puede tener matches pendientes, pedigríes activos, etc. — ver diccionario de errores más abajo).

## 🔍 14–15. Comparador y exportador de perfiles

Comparación puntual entre perfiles y exportación controlada de perfiles/información asociada para intercambio institucional.

## 📊 16. Gestor de coincidencias y cálculos forenses

Es el módulo más extenso del manual (más de 30 páginas). Cubre:

- **Perfil agrupador**, sistemas compartidos y porcentaje de alelos compartidos.
- **Estados de una coincidencia**: pendiente, descartada, confirmada, en conflicto.
- **Escenarios** de prueba (inspirados en LRmix Studio) para evaluar hipótesis alternativas sobre mezclas.
- **Interpretación del LR** (Likelihood Ratio) según el tipo de comparación, con una sección específica de recomendación normativa para su lectura pericial.
- Descarte masivo de coincidencias.

## 🧾 17–18. Auditoría y notificaciones

Registro detallado de acciones (auditoría y trazabilidad) y sistema de notificaciones con búsqueda avanzada y filtros — ver también [[Estándares y mejores prácticas]].

## 🏷️ 19. Tipificación de motivos

Catalogación del motivo/finalidad de cada análisis o consulta.

## 🧭 20. Búsqueda de personas (MPI)

Sección extensa (~60 páginas) sobre el ciclo de vida completo de un caso de personas desaparecidas: creación y estados del caso, metadata, asociación de perfiles de referencia y NN post mortem, construcción del **genograma/pedigrí**, chequeo de consistencia, activación de la búsqueda, screening mitocondrial, gestor de coincidencias específico de MPI, escenarios, trazabilidad del pedigrí y agrupación (collapsing) de restos.

## 🌐 21. Interconexión de instancias

Condiciones y funcionamiento del intercambio automático de perfiles y notificaciones de coincidencias entre instancias jerárquicas (local/regional/nacional) — detalle técnico en [[Arquitectura del software]].

## 📄 22. Reportes

Generación de informes y exportación de resultados forenses (PDF/CSV) — ver detalle técnico de la generación de PDF (Flying Saucer + iText) documentado en el propio repositorio.

## 📎 Anexos técnicos

| Anexo | Contenido |
|---|---|
| **I** | Algoritmo de búsqueda de coincidencias de STR: definiciones de locus, alelo, genotipo, genotipificación y niveles de exigencia (alta/media/baja) |
| **II** | Motor de cálculos estadísticos por default: inferencia del número de aportantes, cálculo de LR, incorporación de drop-out/drop-in y estructura poblacional |
| **III** | Interpretación de estadísticas de evidencias: marco de hipótesis, alcance y limitaciones |
| **IV** | Diccionario de errores frecuentes (códigos `E0101`–`E0802`) — el diccionario completo y actualizado se publica en el repositorio público del proyecto |
| **V** | Marco de seguridad y protección de datos personales — ver [[Estándares y mejores prácticas]] |

---

> El manual está dirigido a genetistas forenses, operadores técnicos, responsables de bases de datos, legisladores, comunidad académica y ONGs.
