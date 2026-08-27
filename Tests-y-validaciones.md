GENis combina **pruebas automatizadas de software** (verificación de que el código hace lo que se espera) con **validaciones científico-estadísticas** (verificación de que los modelos de likelihood ratio y los algoritmos de matching son correctos desde el punto de vista de la genética forense). Ambas dimensiones son necesarias: la primera da confiabilidad de ingeniería, la segunda da validez pericial.

---

## 🧪 Pruebas automatizadas de software

El código legacy (`app/`) incluye una batería de tests unitarios y de integración organizada por dominio:

```
test/probability   test/pedigrees     test/matching     test/bulkupload
test/security       test/profile       test/search       test/laboratories
test/scenarios      test/configdata    test/kits         test/connections
test/controllers    test/user          test/stats        test/disclaimer
test/audit          test/motive        test/trace        test/types
test/profiledata    test/util          test/inbox        test/specs
```

- **Framework:** ScalaTest sobre Play (`scalatestplus % play_2.11`), con mocks de servicios web vía `play-mockws`.
- **Cobertura mínima objetivo:** el build define `ScoverageKeys.minimumCoverage := 80` (80% de cobertura), excluyendo modelos autogenerados y vistas (`models\..*`, `views\..*`). Actualmente configurado en modo no bloqueante (`failOnMinimumCoverage := false`), es decir que informa la métrica pero no rompe el build si no se alcanza.
- **Linting:** `sbt scalastyle`, para consistencia de estilo de código.
- **Comandos:**

```bash
sbt test
sbt scalastyle
sbt coverage test coverageReport
```

## 🧬 Validación estadística de los algoritmos de matching

El paper *"GENis, an open-source multi-tier forensic DNA information system"* (Chernomoretz et al., *Forensic Science International: Reports* 2 (2020) 100132) documenta el estudio de validación del motor forense clásico (no MPI/DVI):

- **Diseño del estudio:** simulación de una base de 330 perfiles (25 genotipos "semilla", copias con alelos raros, perfiles familiares —padre/hermano—, perfiles derivados de mezclas de 2 y 3 aportantes con 100%/75%/50% de alelos compartidos, y 200 perfiles independientes aleatorios), usando frecuencias alélicas de los 15 loci STR autosómicos centrales de CODIS y del núcleo europeo (CSF1PO, FGA, TH01, TPOX, vWA, D3S1358, D5S818, D7S820, D8S1179, D13S317, D16S539, D18S51, D21S11, D2S1338, D19S433).
- **Metodología de referencia:** estrategia de simulación equivalente a la usada para validar **SmartRank** (Benschop et al.), y comparación conceptual contra **LRmix Studio** / el paquete **forensim** (R), herramientas de referencia de la comunidad forense abierta.
- **Escenarios de drop-out:** perfiles de mezcla alterados eliminando 0%, 20% y 50% de su contenido alélico para simular ausencia nula, moderada o severa de señal (drop-out), con tasa de drop-out fija de 0.01, probabilidad de drop-in de 0.05 y corrección theta (subestructura poblacional) de 0.01 en los cálculos de LR.
- **Resultado:** el estudio evalúa cada uno de los 330 perfiles bajo hipótesis de fiscalía y de defensa, calculando el LR correspondiente y comparando su poder estadístico para distinguir aportantes reales de no aportantes.

## 🌳 Validación del motor de parentesco (MPI)

El paper *"The Missing Person problem through the lens of information theory"* (Marsico, Sibilla, Escobar, Chernomoretz; *Forensic Science International: Genetics* 70 (2024) 103025) es la base científica del motor de redes bayesianas usado por el módulo MPI:

- Propone métricas de teoría de la información para cuantificar el contenido informativo de un pedigrí y priorizar qué parientes conviene genotipificar.
- Demuestra la relación formal entre esas métricas y los valores de likelihood ratio que GENis reporta en el módulo de búsqueda de personas.
- La metodología está implementada y publicada de forma independiente en el paquete **`forensIT`** (disponible en CRAN), lo que permite a terceros reproducir y auditar los cálculos fuera del propio sistema — en línea con el principio de transparencia algorítmica declarado en [[Gobernanza]].

## 🔎 Revisión y auditoría de código

Según el **Anexo V** del Manual de Usuario ("Marco de Seguridad y Protección de Datos Personales"), el equipo de desarrollo se compromete a:

- Mantener la base de código bajo principios de ciencia abierta y reproducibilidad.
- Someter a revisión periódica externa el despliegue **y** el código fuente.
- Atender vulnerabilidades reportadas mediante un proceso documentado de divulgación responsable (ver [[Modelos de soporte]]).

La licencia **AGPL-3.0** (ver [[Licencia del software]]) habilita explícitamente la auditoría independiente del código por cualquier institución usuaria o tercero acreditado — un requisito reiterado en las recomendaciones de la Comisión de ADN de la ISFG sobre transparencia y reproducibilidad de sistemas bioestadísticos forenses.

## 📚 Referencias

- Chernomoretz, A. et al. (2020). *GENis, an open-source multi-tier forensic DNA information system.* Forensic Science International: Reports, 2, 100132. https://doi.org/10.1016/j.fsir.2020.100132
- Marsico, F. et al. (2024). *The Missing Person problem through the lens of information theory.* Forensic Science International: Genetics, 70, 103025. https://doi.org/10.1016/j.fsigen.2024.103025

---

> **Nota:** esta página no incluye reportes de cobertura de tests actuales ni resultados numéricos actualizados de las simulaciones (no forman parte del material de referencia disponible). Si se dispone de reportes de CI/cobertura recientes, agregarlos aquí.
