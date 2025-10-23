# Hoja de Referencia Rápida de GitFlow
## Guía de Una Página para Uso Diario

---

## Estructura de Ramas

```
main (solo código de producción)
  │
  └── develop (rama de integración)
        ├── feature/recoleccion-granos
        ├── feature/perfiles-tostado
        ├── feature/inventario-bodega
        │
        └── release/1.0.0 → se fusiona a main + develop
              │
              └── hotfix/arreglo-critico → se fusiona a main + develop
```

---

## Flujos de Trabajo Comunes

### Empezando de Cero
```bash
# Inicializar GitFlow en repositorio
git flow init -d

# Resultado: Crea ramas main y develop
```

### Trabajo Diario de Características
```bash
# Iniciar nueva característica
git flow feature start nombre-caracteristica

# Trabajar en código...
git add .
git commit -m "feat(modulo): descripción"

# Terminar característica (se fusiona a develop)
git flow feature finish nombre-caracteristica
```

### Preparando un Lanzamiento
```bash
# Iniciar lanzamiento desde develop
git flow release start 1.0.0

# Hacer ajustes finales, actualizar versión
git commit -m "chore: preparar lanzamiento 1.0.0"

# Terminar lanzamiento (se fusiona a main y develop, crea etiqueta)
git flow release finish 1.0.0
```

### Arreglo de Emergencia en Producción
```bash
# Iniciar hotfix desde main
git flow hotfix start bug-critico

# Arreglar el bug
git add .
git commit -m "fix(modulo): descripción del arreglo"

# Terminar hotfix (se fusiona a main y develop)
git flow hotfix finish bug-critico
```

---

## Convenciones de Nomenclatura de Ramas

| Tipo | Prefijo | Ejemplo | Rama Base |
|------|--------|---------|-------------|
| Característica | `feature/` | `feature/login-usuario` | develop |
| Lanzamiento | `release/` | `release/2.1.0` | develop |
| Hotfix | `hotfix/` | `hotfix/parche-seguridad` | main |

---

## Mensajes de Commit Convencionales

```bash
# Características
git commit -m "feat(auth): agregar login OAuth"

# Correcciones de errores
git commit -m "fix(api): manejar respuesta nula"

# Documentación
git commit -m "docs(readme): actualizar instrucciones de configuración"

# Mantenimiento/tareas
git commit -m "chore(deps): actualizar dependencias"

# Refactorización
git commit -m "refactor(db): optimizar consultas"
```

**Formato:** `tipo(alcance): descripción`

---

## Comandos Útiles de Git

```bash
# Ver todas las ramas
git branch -a

# Ver rama actual
git branch --show-current

# Log bonito
git log --oneline --graph --all

# Ver etiquetas
git tag

# Verificar estado
git status

# Mostrar commits recientes
git log -5 --oneline
```

---

## Referencia de Comandos GitFlow

### Características
```bash
git flow feature start <nombre>      # Crear rama de característica
git flow feature finish <nombre>     # Fusionar a develop
git flow feature publish <nombre>    # Enviar a remoto
git flow feature pull <nombre>       # Traer desde remoto
```

### Lanzamientos
```bash
git flow release start <version>   # Crear rama de lanzamiento
git flow release finish <version>  # Fusionar a main + develop
git flow release publish <version> # Enviar a remoto
```

### Hotfixes
```bash
git flow hotfix start <nombre>       # Crear hotfix desde main
git flow hotfix finish <nombre>      # Fusionar a main + develop
```

---

## Árbol de Decisión: ¿Qué Rama?

```
¿Nueva característica? 
  └─> git flow feature start

¿Listo para lanzar?
  └─> git flow release start

¿Producción está rota?
  └─> git flow hotfix start

¿Solo investigando?
  └─> Quedarse en develop, no crear rama aún
```

---

## Errores Comunes a Evitar

**NO** hacer commit directamente a main  
**SÍ** usar ramas release o hotfix

**NO** crear características desde main  
**SÍ** crear características desde develop

**NO** agregar características a ramas release  
**SÍ** solo pulir lanzamientos (docs, versiones)

**NO** olvidar terminar ramas  
**SÍ** limpiar terminando ramas

**NO** fusionar manualmente  
**SÍ** usar comandos `git flow finish`

---

## Ciclo de Vida de Rama Feature

```
1. INICIAR:   develop → feature/mi-caracteristica
2. TRABAJAR:  Múltiples commits en rama feature
3. TERMINAR:  feature/mi-caracteristica → develop (fusionada)
4. LIMPIAR:   feature/mi-caracteristica eliminada automáticamente
```

---

## Versionado Semántico

```
MAYOR.MENOR.PARCHE
  │     │     │
  │     │     └─ Correcciones de errores, hotfixes (1.0.0 → 1.0.1)
  │     └─────── Nuevas características, compatible con versiones anteriores (1.0.0 → 1.1.0)
  └───────────── Cambios incompatibles (1.0.0 → 2.0.0)
```

**Ejemplos:**
- `1.0.0` → Primer lanzamiento
- `1.0.1` → Hotfix aplicado
- `1.1.0` → Nueva característica agregada
- `2.0.0` → Cambio incompatible

---

## Ruta de Aprendizaje

1. **Semana 1**: Dominar flujo de trabajo de características
2. **Semana 2**: Practicar características paralelas
3. **Semana 3**: Aprender proceso de lanzamiento
4. **Semana 4**: Entender hotfixes
5. **Continuo**: Perfeccionar mensajes de commit

---

## Comparación de Flujos de Trabajo

| Flujo de Trabajo | Se Ramifica Desde | Se Fusiona A | Cuándo Usar |
|----------|---------------|-----------|-------------|
| Característica | develop | develop | Nueva funcionalidad |
| Lanzamiento | develop | main + develop | Preparando despliegue |
| Hotfix | main | main + develop | Arreglo de emergencia |

---

## Reglas de Protección de Ramas

**Proteger estas ramas:**
- `main` - No commits directos, requiere PR
- `develop` - No commits directos, requiere PR

**Permitir commits directos:**
- `feature/*` - Trabajo personal
- `release/*` - Preparación de lanzamiento
- `hotfix/*` - Arreglos de emergencia

---

## Escenario del Mundo Real

**Situación:** Tienes 3 ingenieros, un lanzamiento el viernes, y un bug de producción el martes.

**Solución:**
```bash
# Ingeniero 1
git flow feature start perfil-usuario
# ... trabajar en característica

# Ingeniero 2  
git flow feature start sistema-pagos
# ... trabajar en característica

# Martes: ¡Bug descubierto!
# Ingeniero 3
git flow hotfix start timeout-pagos
git flow hotfix finish timeout-pagos
# → Main arreglado inmediatamente, develop obtiene el arreglo también

# Jueves: Preparar lanzamiento
git flow release start 2.1.0
# Ambas características fusionadas a develop primero
git flow release finish 2.1.0

# Viernes: ¡Lanzamiento desplegado!
```

---

## Consejos Pro

1. **Hacer commit seguido** - Commits pequeños son más fáciles de revisar
2. **Terminar ramas** - No dejar ramas obsoletas
3. **Traer develop regularmente** - Mantenerse actualizado
4. **Probar en develop** - Antes de crear lanzamiento
5. **Etiquetar todo** - Cada lanzamiento obtiene una etiqueta
6. **Escribir buenos mensajes** - Tu yo futuro te lo agradecerá

---

## Enlaces Rápidos

- **Artículo Original**: https://nvie.com/posts/a-successful-git-branching-model/
- **git-flow-avh**: https://github.com/petervanderdoes/gitflow-avh
- **Commits Convencionales**: https://www.conventionalcommits.org/

---

## Ejemplo Café Pura Vida

```bash
# Ejemplo de flujo de trabajo completo
cd cafe-pura-vida
git flow init -d

# Característica 1: Recolección de granos
git flow feature start recoleccion-granos
# ... programar la característica
git commit -m "feat(productores): agregar registro de cosecha"
git flow feature finish recoleccion-granos

# Característica 2: Tostadoras  
git flow feature start perfiles-tostado
# ... programar la característica
git commit -m "feat(tostadoras): agregar perfiles de tostado"
git flow feature finish perfiles-tostado

# Crear lanzamiento
git flow release start 1.0.0
echo "1.0.0" > VERSION
git commit -m "chore: aumentar versión a 1.0.0"
git flow release finish 1.0.0

# Hotfix
git flow hotfix start arreglo-temperatura
# ... arreglar bug crítico
git commit -m "fix(tostadoras): agregar validación de temperatura"
git flow hotfix finish arreglo-temperatura

# Resultado: ¡v1.0.1 en producción!
```
