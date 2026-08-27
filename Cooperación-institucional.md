## 🎯 Por qué la cooperación institucional es central en GENis

El diseño de GENis parte de una premisa explícita en su documentación: *"los criminales no respetan fronteras — de hecho, se benefician de la débil coordinación entre jurisdicciones fragmentadas e independientes"*. La falta de intercambio de información entre esos dominios aislados aumenta las oportunidades de los delincuentes de permanecer sin ser detectados. Por eso, uno de los objetivos de diseño de GENis —junto con la identificación forense y la búsqueda de personas desaparecidas— es la **cooperación judicial regional e internacional**.

## 🏗️ El módulo de interconexión de instancias

GENis implementa este objetivo mediante una **arquitectura jerárquica multi-tier** (ver [[Arquitectura del software]]):

- **Nodos de laboratorio** (instancias locales) → **registros regionales** → **registro nacional**.
- Carga automática de perfiles a nodos superiores y ejecución de queries automáticas entre instancias, con notificación de coincidencias a los nodos inferiores involucrados.
- Comunicación cifrada con certificados SSL/TLS entre instancias, y posibilidad de VPN.

Este mismo mecanismo, escalado a nivel de país, es el que sostiene la cooperación **internacional**: cada instancia nacional puede federarse con las de otros países bajo acuerdos bilaterales o multilaterales, sin requerir un cambio de arquitectura.

## 🌎 Casos de adopción y cooperación real

- **Argentina** es un país federal con 24 provincias autónomas; en los últimos 15 años, 19 de ellas crearon bases de datos genéticas propias con criterios distintos sobre delitos aplicables y estado procesal del imputado. GENis busca **armonizar esas políticas** entre provincias y facilitar el intercambio de datos a escala regional, nacional e internacional.
- A nivel internacional, GENis fue adoptado por la **Fiscalía General de Justicia de la Ciudad de México** y por el único **laboratorio forense de República Dominicana**.
- Hay conversaciones activas con instituciones públicas de otros países de América Latina.
- El proyecto reconoce colaboración técnica de especialistas de **España, México, República Dominicana, Costa Rica, Perú, Argentina y Estados Unidos**, además del apoyo del **Banco Interamericano de Desarrollo (BID)**.

## 🕊️ GENis como bien público digital

GENis fue concebido como parte de un proyecto **abierto y colaborativo** para mejorar la administración de justicia a nivel mundial, cumpliendo con el **Objetivo de Desarrollo Sostenible 16 (ODS 16)** de Naciones Unidas ("Paz, justicia e instituciones sólidas"). Fue resultado de la sinergia entre academia, industria y gobierno, y su desarrollo se guio por:

- El **Estándar de Bienes Públicos Digitales** (Digital Public Goods Alliance).
- Los **Principios de Desarrollo Digital** (Digital Impact Alliance).

## ⚖️ Frente a alternativas cerradas

A diferencia de **CODIS** (FBI, EE.UU.), que requiere un memorando de entendimiento (MOU) específico y no es de código abierto, o de productos comerciales que cubren solo un subconjunto de funcionalidades (FSS-iD, eQMS, RapidDNA, Small Pond, Bode Match), **GENis es el único software de base de datos de ADN forense disponible públicamente para uso inmediato sin condiciones contractuales previas**, lo que reduce la barrera de entrada para países o jurisdicciones con menos recursos.

## 📚 Referencias

- Sibilla, G., Schapachnik, F., Escobar, M.S. (2024). *GENis: Open Source Forensic Genetics Software for Judicial Cooperation.* Communications of the ACM, 67(8), 68–69. https://doi.org/10.1145/3653291
- Chernomoretz, A. et al. (2020). *GENis, an open-source multi-tier forensic DNA information system.* Forensic Science International: Reports, 2, 100132.

---

> No se cuenta con material de referencia sobre acuerdos de cooperación específicos, convenios firmados o mecanismos formales de gobernanza multilateral (más allá de lo descripto arriba); si existe documentación institucional adicional, se puede ampliar esta página.
