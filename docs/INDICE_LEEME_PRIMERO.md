# Paquete de Serie de Videos de GitFlow - Índice Completo

**Proyecto:** Tutorial de GitFlow para Café Pura Vida  
**Creado:** Octubre 2025  
**Propósito:** Capacitación de equipos en estrategia de ramificación GitFlow  
**Total de Videos:** 6 (aproximadamente 3.5 minutos combinados)

---

## Contenidos del Paquete

### Scripts de Video (formato asciinema)

| # | Nombre de Archivo | Duración | Tema | Tickets Cubiertos |
|---|----------|----------|-------|-----------------|
| 1 | `video1-gitflow-init.cast` | 30s | Inicialización y configuración de repositorio | Ticket #7 |
| 2 | `video2-feature-workflow.cast` | 40s | Flujo de trabajo de ramas feature | Ticket #1 |
| 3 | `video3-parallel-features.cast` | 40s | Desarrollo paralelo | Tickets #2 (Tostadoras), #3 (Bodega) |
| 4 | `video4-merging-features.cast` | 30s | Integración y fusión | N/A |
| 5 | `video5-release-workflow.cast` | 35s | Proceso de lanzamiento | v1.0.0 |
| 6 | `video6-hotfix-workflow.cast` | 40s | Hotfix de emergencia | Ticket #6 (Tostadoras) → v1.0.1 |

### Archivos de Documentación

| Nombre de Archivo | Propósito | Secciones |
|----------|---------|----------|
| `README.md` | Documentación principal del paquete | Resumen, inicio rápido, flujo de trabajo de producción |
| `SETUP.md` | Instrucciones de instalación | macOS, Linux, configuración de Warp, solución de problemas |
| `VIDEO_STORYTELLING_GUIDE.md` | Scripts de narración y notas de enseñanza | Scripts completos para los 6 videos |
| `GITFLOW_CHEATSHEET.md` | Tarjeta de referencia rápida | Comandos, flujos de trabajo, árbol de decisión |


## Ruta de Aprendizaje

1. Leer `SETUP.md` - Instalar herramientas
2. Reproducir `video1-gitflow-init.cast` - Entender estructura
3. Leer `PASO_A_PASO_GITFLOW.md` - Aprender conceptos
4. Reproducir videos restantes en orden
5. Practicar con proyecto real
6. Mantener `GITFLOW_CHEATSHEET.md` a la mano

---

## Estructura del Proyecto Café Pura Vida

```
cafe-pura-vida/
├── src/
│   ├── producers/
│   │   └── farmer_registry.py      (Ticket #1)
│   ├── toasters/
│   │   └── roast_profiles.py       (Ticket #2, #6)
│   ├── wharehouse/
│   │   └── inventory.py            (Ticket #3)
│   └── sellers/
│       └── orders.py                (Ticket #4)
├── README.md                         (Ticket #5)
└── VERSION                           (v1.0.0, v1.0.1)
```

---

## Conceptos Cubiertos

### Video 1: Fundamentos
- Git vs GitFlow
- Ramas Main vs Develop
- Convenciones de nomenclatura de ramas
- Inicialización de repositorio

### Video 2: Trabajo Diario
- Creación de ramas feature
- Commits convencionales
- Aislamiento de código
- Completar características

### Video 3: Trabajo en Equipo
- Desarrollo paralelo
- Independencia de ramas
- Múltiples ingenieros
- Cambio de contexto

### Video 4: Integración
- Fusión secuencial
- Evitación de conflictos
- Historial de Git
- Pruebas en develop

### Video 5: Despliegue
- Ramas de lanzamiento
- Etiquetado de versiones
- Fusión dual (main + develop)
- Versionado semántico

### Video 6: Respuesta de Emergencia
- Hotfix desde producción
- Arreglos de bugs críticos
- Versionado de parches
- Integración dual

## Matriz de Contenido de Videos

| Video | Ramas Creadas | Commits Hechos | Fusiones | Etiquetas Creadas |
|-------|------------------|--------------|--------|--------------|
| 1 | main, develop | 0 | 0 | 0 |
| 2 | feature/recoleccion-granos | 1 | 1 | 0 |
| 3 | feature/tostado, feature/bodega | 2 | 0 | 0 |
| 4 | Ninguna | 0 | 2 | 0 |
| 5 | release/1.0.0 | 1 | 2 | 1 (1.0.0) |
| 6 | hotfix/validacion-temp | 1 | 2 | 1 (1.0.1) |
| **Total** | **7** | **5** | **7** | **2** |

## Métricas de Éxito

Después de completar estos videos, tu equipo debería:

- [ ] Entender la estructura de GitFlow (main, develop, feature, release, hotfix)
- [ ] Crear ramas feature independientemente
- [ ] Escribir mensajes de commit convencionales
- [ ] Completar el flujo de trabajo de lanzamiento
- [ ] Manejar hotfixes de emergencia
- [ ] Mantener historial limpio de git
- [ ] Trabajar en paralelo sin conflictos

---

## Recursos de Soporte

### Incluidos en el Paquete
- Documentación completa (4 archivos)
- Ejemplos funcionales (6 archivos .cast)
- Notas de enseñanza (scripts completos)
- Referencia rápida (hoja de referencia)

### Recursos Externos
- Artículo original de GitFlow
- Documentación git-flow-avh
- Documentación asciinema
- Especificación de commits convencionales

---

## Notas Finales

Este paquete representa un sistema de capacitación completo y listo para producción para GitFlow. Todo lo que necesitas está incluido:

Instrucciones de instalación  
Scripts de video (como archivos asciinema)  
Narración completa con cronometraje  
Notas de enseñanza y objetivos de aprendizaje  
Materiales de referencia rápida  
Proyecto de ejemplo del mundo real  

**Tus próximos pasos:**
1. Revisar este índice
2. Leer README.md para resumen
3. Seguir SETUP.md para instalar herramientas
4. Previsualizar archivos .cast
5. Estudiar PASO_A_PASO_GITFLOW.md


**Creado por el Ing Jimmy Figueroa jimmy@thebearsoft.com con ilusión para equipos de ingeniería aprendiendo GitFlow**

**¡Pura Vida!**