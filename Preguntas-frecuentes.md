Preguntas frecuentes recopiladas a partir del Manual de Usuario y del Manual de Instalación de GENis. No reemplazan la documentación completa — ver [[Manual de Usuario / Administrador]] e [[Instalación del software]] para el detalle operativo.

---

### ¿Cómo obtengo una cuenta en GENis?

Se solicita al administrador del sistema. GENis usa autenticación de doble factor (2FA), por lo que al completar el formulario de alta se debe vincular una aplicación de contraseñas de un solo uso (OTP) como **Google Authenticator** o **FreeOTP** antes de poder confirmar la solicitud.

### El código OTP de mi celular no funciona, ¿por qué?

La causa más frecuente es un **desfasaje horario** entre el teléfono y el servidor: el código OTP se regenera cada 30 segundos y depende de que ambos relojes estén sincronizados. Se recomienda activar la sincronización automática de hora del teléfono, o verificarla manualmente contra un servicio de hora confiable.

### Olvidé mi contraseña, ¿cómo la recupero?

Un administrador debe primero cambiar el estado de la cuenta a **"Pendiente de reset"**. Solo en ese estado el propio usuario puede usar la opción "Olvidé mi contraseña/TOTP" para generar una clave nueva. Si la cuenta no está en ese estado, el sistema no permite el blanqueo.

### ¿Por qué no puedo modificar o eliminar un perfil?

El sistema bloquea ciertas operaciones para preservar la integridad de las coincidencias y la cadena de custodia. Casos típicos (ver diccionario de errores, Anexo IV del manual):

- El perfil tiene **coincidencias confirmadas o pendientes** (`E0112`).
- El perfil está asociado a un **pedigrí activo o en construcción** en el módulo MPI/DVI (`E0126`).
- El perfil tiene **matches de MPI/DVI pendientes** de resolución (`E0129`).
- El perfil está en un estado que no admite modificaciones (`E0106`).

### ¿Por qué no puedo activar un pedigrí de búsqueda de personas (MPI)?

El error más común es no tener asociada una **base de datos de frecuencias** poblacional al pedigrí (`E0201`) — es un requisito previo para que el sistema pueda calcular el likelihood ratio.

### ¿Qué significa que una coincidencia esté "en conflicto"?

En el gestor de coincidencias, cuando dos genetistas evalúan el mismo match, sus estados posibles son: **pendiente** (falta validación), **descartada** (ambas partes coinciden en descartarla), **confirmada** (ambas partes la validan) o **en conflicto** (una parte confirmó y la otra descartó). En caso de conflicto, las partes involucradas deben contactarse para resolverlo.

### ¿Puedo instalar GENis sin conexión a Internet?

Sí. El manual de instalación contempla dos modalidades: instalación de los paquetes base (Debian, dependencias) descargándolos de Internet, o instalación desde medios ópticos/USB cuando el laboratorio no tiene conectividad.

### ¿GENis requiere hardware especializado?

No. Corre sobre hardware de servidor estándar (ver requerimientos actualizados en [[Arquitectura del software]]); no requiere GPU ni hardware forense propietario. Sí requiere que cada usuario final tenga un smartphone compatible con Google Authenticator o FreeOTP para el segundo factor de autenticación.

### ¿Puedo auditar el código fuente o los cálculos estadísticos?

Sí. GENis se distribuye bajo licencia **AGPL-3.0**, que garantiza el acceso al código fuente completo (ver [[Licencia del software]]). Además, los modelos de cálculo de LR están documentados en detalle en los Anexos I–III del Manual de Usuario para permitir su reproducción independiente, y la metodología del motor de parentesco (MPI) está publicada de forma separada en el paquete de R `forensIT` (ver [[Tests y validaciones]]).

### ¿GENis puede compartir información entre distintos laboratorios o países?

Sí, mediante el módulo de **interconexión de instancias**, que permite estructurar una red jerárquica local → regional → nacional (e incluso internacional bajo acuerdo entre instituciones). Ver [[Cooperación institucional]].

---

> Preguntas sobre licenciamiento comercial, costos, plazos de soporte o SLA no están cubiertas por el material de referencia disponible — ver [[Modelos de soporte]] y [[Modelo de SLA]].
