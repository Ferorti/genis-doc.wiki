Esta página resume el **Procedimiento de Instalación oficial de GENis** (Fundación Sadosky) para el despliegue de una instancia stand-alone en un laboratorio, y agrega notas sobre el entorno de desarrollo actual de este repositorio.

📄 [Manual de instalación de GENis (PDF)](https://github.com/fundacion-sadosky/genis/files/9739746/instalacion.pdf)

> El documento oficial data de 2020/2023 y describe la instalación productiva de referencia sobre Debian. Los números de versión de paquetes de esa guía (Debian 9.4, PostgreSQL 9.6) son los de esa publicación; el entorno de desarrollo de este repositorio usa versiones más nuevas (ver nota al final).

---

## 📋 Estructura del procedimiento oficial

1. **Requerimientos del sistema** — equipamiento, servidor y dispositivo de autenticación.
2. **Instalación del sistema base** — sistema operativo, LDAP, Java, bases de datos.
3. **Instalación de GENis** propiamente dicha.
4. **Configuración de RAID.**
5. **Hardening de seguridad.**

El documento se declara explícitamente como "documento vivo": cada sección indica si está completa o tiene pendientes, y cierra con un registro de control de cambios.

## 🖥️ 1. Requerimientos de equipamiento

Ver el detalle vigente (más exigente que el de la guía de 2020/2023) en [[Arquitectura del software]], sección "Requerimientos de Hardware".

Además del servidor, cada usuario final necesita un teléfono compatible con **Google Authenticator** (Android 2.1+ / iOS 5.0+) o **FreeOTP** (Android 4.0+ / iOS 7.0+) para el segundo factor de autenticación.

## 🏗️ 2. Instalación del sistema base

Orden de instalación documentado en la guía oficial:

1. **Sistema operativo Debian** — instalación desde imagen `netinst` (por Internet) o desde medios ópticos/USB si no hay conectividad.
2. **Servicio de hora (NTP)** — imprescindible para que el segundo factor de autenticación (TOTP) funcione correctamente, ya que los códigos son sensibles al desfasaje horario.
3. **Directorio LDAP (OpenLDAP)** — instalación del paquete y configuración del árbol de directorio específico para GENis (usuarios, roles).
4. **Java Runtime Environment 8** — requerido para ejecutar la aplicación (Scala compila a bytecode JVM 8 en la rama legacy).
5. **Base de datos relacional (PostgreSQL)** — instalación y configuración de las bases `genisdb` y `genislogdb`.
6. **Base de datos no relacional (MongoDB)** — almacenamiento de perfiles genéticos y electroferogramas.

Antes de empezar, se recomienda relevar con el laboratorio: si hay DHCP/DNS propios, la IP fija a usar, máscara y gateway, si hay proxy de salida a Internet, esquema de nombres de host, y quién oficiará de administrador del sistema.

## 📦 3. Instalación de GENis

Despliegue del artefacto empaquetado (`sbt dist` genera el ZIP en `target/universal/`) y configuración inicial de la aplicación sobre la infraestructura ya preparada.

## 💾 4. Configuración de RAID

La guía detalla la configuración de un volumen RAID (hardware o software) para el almacenamiento de datos, acorde al volumen de perfiles esperado.

## 🔒 5. Hardening de seguridad

- Deshabilitar el acceso del usuario `root` vía SSH.
- Configurar una contraseña fuerte para el usuario `root`.
- Configurar el firewall del servidor (`iptables`), restringiendo puertos expuestos.

Ver el detalle ampliado de recomendaciones de seguridad (más allá del hardening de SO) en [[Estándares y mejores prácticas]].

## 🌐 Exposición del servicio

En producción, GENis corre internamente en el puerto **9000** (HTTP) y opcionalmente **9443** (HTTPS directo de Play). El script de post-instalación (`scripts/maintainer/postinst/05_nginx.sh`) configura además un **nginx** como proxy inverso que termina TLS en el puerto estándar **443**, con verificación de certificado de cliente (`ssl_verify_client on`), y reenvía el tráfico a `localhost:9000`.

---

## ⚙️ Entorno de desarrollo local (este repositorio)

Para desarrollo, este repositorio no requiere instalar Debian ni los paquetes nativos: los servicios de infraestructura corren en contenedores (`utils/docker/docker-compose.yml`):

| Servicio | Imagen/puerto en desarrollo |
|---|---|
| PostgreSQL | `postgres:14.9` — puerto 5432 |
| MongoDB (legacy) | `mongo:3.4.20` — puerto 27017 |
| OpenLDAP | `bitnamilegacy/openldap:2.6` — puertos 1389/1636 |
| mongo-express (UI) | puerto 8081 |

El código de aplicación se ejecuta con `sbt run`, alternando entre la rama legacy (`app/`, Java 8, puerto 9000) y la rama modern en desarrollo (`modules/core`, Java 17, puerto 9001) mediante:

```bash
./switch.sh legacy && sdk use java 8.0.472-amzn
./switch.sh modern && sdk use java 17.0.17-amzn
```

Configuración de desarrollo en `application-dev.conf` (copiado desde `application-dev-template.conf`).
