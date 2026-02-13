# 🏗️ Arquitectura Técnica

## Visión General

GENis está construido exclusivamente sobre **tecnologías open source**, siguiendo una arquitectura modular de tres capas (frontend, servidor de aplicación y capa de persistencia) que garantiza escalabilidad, seguridad y mantenibilidad.

---

## Stack Tecnológico

### Resumen de Tecnologías Open Source

| **Componente**              | **Tecnología**                   | **Propósito**                                                                 |
|-----------------------------|----------------------------------|-------------------------------------------------------------------------------|
| **Lenguaje Backend**        | Scala                            | Lenguaje funcional sobre JVM8                                                 |
| **Framework Web**           | Play! Framework 2.3.x            | Arquitectura reactiva para el servidor de aplicación                          |
| **Base de Datos Relacional**| PostgreSQL 9.6 (con Slick)       | Configuración del sistema, metadatos de perfiles, logs operacionales          |
| **Base de Datos NoSQL**     | MongoDB 3.4 + Apache Spark       | Almacenamiento de perfiles genéticos, algoritmos de matching con MapReduce    |
| **Directorio de Usuarios**  | OpenLDAP                         | Usuarios, roles, permisos, certificados (autenticación y autorización)        |
| **Frontend Framework**      | AngularJS + Bootstrap            | Single-Page Application (SPA) con patrón Model-View-Controller                |
| **Runtime**                 | Java Runtime Environment 8       | Máquina Virtual Java (JVM) para ejecutar código Scala                         |
| **Procesamiento Asíncrono** | Akka                             | Disparador de consultas automáticas al momento del registro de perfiles       |

---

## Arquitectura de Capas

### 1. **Capa de Presentación (Frontend)**

GENis implementa una **Single-Page Application (SPA)** donde el navegador ejecuta el componente frontend siguiendo un patrón Model-View-Controller.

**Tecnologías:**
- **AngularJS:** Framework JavaScript para componentes visuales dinámicos
- **Bootstrap:** Sistema de diseño para layouts responsivos
- **Comunicación:** REST/JSON con el servidor

**Características:**
- Interfaz web completamente funcional desde el navegador
- Comunicación asíncrona con servicios REST
- Renderizado dinámico sin recargas de página

---

### 2. **Capa de Aplicación (Backend)**

**Lenguaje:** Scala (lenguaje funcional sobre JVM8)  
**Framework:** Play! Framework 2.3.x

El servidor de aplicación implementa:
- Servicios REST/JSON para comunicación con el frontend
- Lógica de negocio (validaciones, cálculos estadísticos, gestión de matches)
- Coordinación de tareas asíncronas (Akka para triggering de queries)
- Integración con bases de datos y directorio LDAP

**Arquitectura Reactiva:**
Play! Framework proporciona una arquitectura reactiva que permite:
- Manejo eficiente de múltiples conexiones concurrentes
- Procesamiento asíncrono de operaciones pesadas
- Escalabilidad horizontal

---

### 3. **Capa de Persistencia**

GENis utiliza una **estrategia de persistencia dual** por razones de seguridad y performance:

#### **3.1. Base de Datos Relacional: PostgreSQL 9.6**

**Tecnología de acceso:** Slick (Scala Language-Integrated Connection Kit)

**Almacena:**
- Configuración del sistema
- Metadatos de perfiles genéticos
- Información de causas judiciales y datos filiatorios
- Logs operacionales (`genislogdb`)
- Información de laboratorios y genetistas

**Bases de datos:**
- `genisdb`: Base de datos principal de la aplicación
- `genislogdb`: Base de datos de auditoría y registro de transacciones

#### **3.2. Base de Datos No Relacional: MongoDB 3.4**

**Tecnología de procesamiento:** Apache Spark + MapReduce

**Almacena:**
- Perfiles genéticos completos
- Electroferogramas
- Escenarios de mezclas (mixtures)
- Pedigrees (árboles genealógicos)

**Colecciones principales:**
```javascript
profiles              // Perfiles genéticos
matches               // Resultados de matching
electropherograms     // Datos de electroferogramas
scenarios             // Escenarios de mezclas
pedigrees             // Estructuras de pedigrees
pedigreeMatches       // Matches con pedigrees
```

**Ventajas:**
- Ejecución de algoritmos de matching mediante MapReduce
- Escalabilidad horizontal para grandes volúmenes de perfiles
- Flexibilidad en el esquema de datos genéticos

---

### 4. **Capa de Seguridad y Autenticación**

#### **4.1. Directorio LDAP (OpenLDAP)**

**Propósito:**
- Almacenamiento centralizado de identidades de usuarios
- Gestión de roles y permisos
- Soporte para certificados digitales
- Directorio basado en estándar X.500

**Esquema de dominio:** `genis.local` (configurable por instancia)

#### **4.2. Autenticación de Doble Factor**

GENis implementa una **estrategia de doble autenticación**:

1. **Primer Factor:** Usuario y contraseña (validados contra OpenLDAP)
2. **Segundo Factor:** Contraseña de un solo uso basada en tiempo (TOTP - Time-based One-Time Password)

**Aplicaciones compatibles:**
- **Google Authenticator**
  - Android 2.1+
  - iOS 5.0+
- **FreeOTP**
  - Android 4.0+
  - iOS 7.0+

#### **4.3. Seguridad a Nivel de Sistema Operativo**

**Sistema Base:** Debian 9.4 (Stretch)

**Medidas de hardening implementadas:**

1. **Encriptación de disco completo**
   - LVM (Logical Volume Manager) con volúmenes encriptados
   - Passphrase de al menos 20 caracteres
   - Desbloqueo requerido en cada arranque del servidor

2. **Firewall (iptables)**
   - Restricción de puertos (solo HTTP:9000 y HTTPS:9443 expuestos)
   - Bloqueo de acceso SSH desde redes no autorizadas (opcional)

3. **Control de acceso SSH**
   - Deshabilitación de login root vía SSH
   - Contraseñas fuertes para usuarios privilegiados

#### **4.4. Integridad de Datos (Blockchain - Opcional)**

GENis incluye una funcionalidad **opcional** para verificar la integridad de perfiles genéticos mediante:

- Generación de firmas criptográficas por perfil
- Inclusión de firmas en un ledger distribuido inmutable
- Verificación de autenticidad de perfiles en cualquier momento

> **Nota:** En Argentina, se han establecido acuerdos operacionales con BFA (Blockchain Federal Argentina) para activar esta opción bajo solicitud del sistema judicial.

---

## Flujo de Datos
```
┌─────────────────────────────────────────────────────────────────┐
│                        NAVEGADOR WEB                            │
│                     (AngularJS + Bootstrap)                     │
└───────────────────────────┬─────────────────────────────────────┘
                            │ REST/JSON
                            │ HTTPS (puerto 9443)
┌───────────────────────────▼─────────────────────────────────────┐
│                   SERVIDOR DE APLICACIÓN                        │
│                  (Scala + Play! Framework)                      │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Servicios  │  │    Lógica    │  │   Akka       │         │
│  │   REST/JSON  │  │   de Negocio │  │   (Async)    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└──────┬────────────────────┬────────────────────┬───────────────┘
       │                    │                    │
       │ Slick              │ MongoDB Driver     │ LDAP Protocol
       ▼                    ▼                    ▼
┌──────────────┐   ┌──────────────────┐   ┌────────────────┐
│  PostgreSQL  │   │     MongoDB      │   │   OpenLDAP     │
│   (genisdb   │   │   (MapReduce)    │   │  (genis.local) │
│  genislogdb) │   │                  │   │                │
└──────────────┘   └──────────────────┘   └────────────────┘
   Metadatos           Perfiles              Usuarios/Roles
   Causas              Electroferogramas     Permisos
   Logs                Matches               Certificados
```

---

## Requerimientos de Hardware

### Configuración Mínima

| Componente          | Especificación                               |
|---------------------|----------------------------------------------|
| **Procesador**      | Intel Xeon 2 GHz doble núcleo (o equivalente)|
| **Memoria RAM**     | 3 GB (mínimo requerido) / 12 GB (recomendado)|
| **Almacenamiento**  | 32 GB (SO + aplicaciones base) + 250 GB (datos)|
| **Conectividad**    | Fast Ethernet 1000 MB/s                      |
| **Puerto USB**      | Requerido para backups/transferencias        |

### Configuración Recomendada

| Componente          | Especificación                                    |
|---------------------|---------------------------------------------------|
| **Procesador**      | Intel Core i5 o Xeon E3-1200 v3 @ 3.4 GHz (4 núcleos)|
| **Memoria RAM**     | 12 GB                                             |
| **Almacenamiento**  | 1-5 TB efectivo en RAID 5 (hardware/software)     |
| **Conectividad**    | Gigabit Ethernet                                  |

### Criterio de Almacenamiento

**Tamaño promedio por perfil:** 2-3 MB (incluyendo electroferogramas e imágenes)

**Proyección de capacidad:**
- 1,000 perfiles ≈ 3 GB
- 1,000,000 perfiles ≈ 3 TB

---

## Despliegue y Arquitectura de Red

### Tipos de Nodos

GENis soporta una **arquitectura de red jerárquica tipo árbol**:

1. **Nodos de Laboratorio:** Instancias locales donde se almacenan perfiles
2. **Registros Regionales:** Nodos que integran información de laboratorios afiliados (por región judicial/geográfica)
3. **Registro Nacional:** Nodo maestro que coordina e integra datos de toda la red

### Interconectividad

**Protocolos de comunicación:**
- **SSL/TLS:** Cifrado de comunicaciones entre nodos
- **VPN (opcional):** Túneles seguros para conectividad entre instancias

**Funcionalidades:**
- Carga automática de perfiles a nodos superiores
- Ejecución de queries automáticas en instancias superiores
- Notificación de matches a nodos inferiores involucrados

---

## Configuración de Puertos

| Servicio           | Puerto    | Protocolo | Propósito                              |
|--------------------|-----------|-----------|----------------------------------------|
| HTTP               | 9000      | TCP       | Acceso web (redirige a HTTPS)          |
| HTTPS              | 9443      | TCP       | Acceso web seguro (recomendado)        |
| PostgreSQL         | 5432      | TCP       | Base de datos relacional (interno)     |
| MongoDB            | 27017     | TCP       | Base de datos NoSQL (interno)          |
| OpenLDAP           | 389/636   | TCP       | Directorio (interno, 636 con TLS)      |
| SSH                | 22        | TCP       | Administración remota (opcional)       |

> **Nota:** Los puertos internos (PostgreSQL, MongoDB, LDAP) deben estar protegidos por firewall y no expuestos públicamente.



