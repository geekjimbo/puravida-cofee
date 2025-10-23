# Serie de Videos de GitFlow - Guía de Narrativa y Locución
## Proyecto Café Pura Vida

---

## VIDEO 1: Inicialización de GitFlow (30 segundos)

**Ver el video:** https://asciinema.org/a/Lr4F7VNb24JVEJIhHX4qG9G9V

### Arco Narrativo
**Fase de Configuración** - Estableciendo las bases para un desarrollo profesional

### Mensaje Clave
"Cada gran proyecto de software comienza con una estructura de control de versiones apropiada. GitFlow nos brinda un marco probado en batalla para gestionar nuestro código desde el desarrollo hasta la producción."

### Explicación del Video

"¡Bienvenidos al proyecto Café Pura Vida! Hoy vamos a configurar GitFlow - un modelo de ramificación que mantendrá nuestro sistema de seguimiento de café organizado mientras crecemos."

"Primero, inicializamos nuestro repositorio Git y configuramos nuestra identidad. Esto le dice a Git quién está haciendo estos cambios - esencial para la colaboración en equipo."

"Ahora viene la magia: 'git flow init -d'. Este único comando crea toda nuestra estructura de ramas - una rama main para código listo para producción, y una rama develop donde integraremos todas nuestras características."

"Fíjate cómo GitFlow automáticamente configura los prefijos de rama: feature/, release/, hotfix/. Estas convenciones mantendrán nuestro repositorio limpio y predecible."

"¡Y así de fácil, estamos listos para empezar a construir! Ahora tenemos dos ramas: main para producción, y develop donde prepararemos nuestras nuevas características."

### Principios Técnicos Destacados
1. **Separación de Responsabilidades**: Ramas Main vs Develop
2. **Convención sobre Configuración**: Prefijos estándar
3. **Protección de Ramas**: El código de producción se mantiene limpio
4. **Colaboración en Equipo**: Estructura consistente para todos los desarrolladores

### Puntos de Conversación
- Por qué necesitamos dos ramas permanentes
- La importancia de la rama develop como punto de integración
- Cómo GitFlow previene despliegues accidentales a producción
- El papel de las convenciones de nomenclatura de ramas

---

## VIDEO 2: Flujo de Trabajo de Ramas Feature (40 segundos)

**Ver el video:** https://asciinema.org/a/OEQlPEHIral75i6c9JJH0zAPq

### Arco Narrativo
**Fase de Desarrollo** - Construyendo nuestra primera característica en aislamiento

### Mensaje Clave
"Las ramas feature nos permiten desarrollar nueva funcionalidad sin tocar el código de producción. Trabajar en aislamiento, integrar cuando esté listo."

### Explicación del Video

"Vamos a construir nuestra primera característica: el sistema de recolección de granos. En GitFlow, usamos 'git flow feature start' para crear una rama dedicada que surge de develop."

"¿Viste lo que pasó? Ahora estamos en feature/recoleccion-granos - completamente aislados de tanto main como develop. Podemos experimentar, romper cosas, e iterar sin afectar a nadie más."

"Ahora escribimos nuestro código. Estoy creando la clase RegistroFinca que rastrea las cosechas de café de nuestros productores costarricenses. Fíjate cómo nuestra característica encapsula todo: la lógica, validación, y nuestro compromiso con no usar aditivos artificiales."

"Es hora de hacer commit con un mensaje convencional: 'feat(productores): añadir funcionalidad de registro de cosecha'. El prefijo 'feat' le dice a todos que es una nueva característica, y 'productores' identifica el módulo."

"Finalmente, 'git flow feature finish' combina nuestro trabajo de vuelta a develop y limpia la rama feature. Limpio, simple, profesional."

### Principios Técnicos Destacados
1. **Aislamiento de Ramas**: Las características no interfieren entre sí
2. **Commits Convencionales**: Mensajes de commit semánticos
3. **Merge Automático**: GitFlow maneja el merge a develop
4. **Limpieza de Ramas**: Las características terminadas se eliminan automáticamente
5. **Merges Fast-Forward**: Historial de git limpio

### Puntos de Conversación
- Por qué ramificamos desde develop, no desde main
- La importancia de nombres descriptivos de ramas
- Cómo los commits convencionales ayudan con la generación de changelog
- El proceso automático de merge y limpieza
- Cómo esto habilita flujos de trabajo de revisión de código (PRs irían aquí)

---

## VIDEO 3: Desarrollo de Características Paralelas (40 segundos)

**Ver el video:** https://asciinema.org/a/OFOF90jsoQXbxlM59q6IfC4LP

### Arco Narrativo
**Fase de Colaboración** - Múltiples ingenieros trabajando simultáneamente

### Mensaje Clave
"El poder de GitFlow brilla cuando múltiples desarrolladores trabajan en paralelo. Cada característica permanece aislada hasta que está lista para integrar."

### Explicación del Video

"Los equipos reales trabajan en múltiples características simultáneamente. Veamos GitFlow en acción con dos ingenieros trabajando al mismo tiempo. El Ingeniero 2 comienza la característica de perfiles de tostado mientras el Ingeniero 3 empieza el inventario de bodega."

"Fíjate en el flujo de trabajo: El Ingeniero 2 crea feature/perfiles-tostado desde develop, escribe código para nuestro sistema de tostadoras con cuatro niveles de tostado, lo confirma, pero aún no lo termina."

"Mientras tanto, de vuelta en develop, el Ingeniero 3 comienza su propia rama de característica: inventario-bodega. Esto es completamente independiente del trabajo de tostadoras. Crean el sistema de gestión de inventario de bodega con seguimiento de lotes."

"Mira nuestra estructura de ramas ahora: Tenemos develop, más dos ramas de características activas. Cada ingeniero tiene su propio espacio de trabajo. Sin conflictos, sin pisarse los pies."

"Esta es la ventaja de GitFlow: desarrollo paralelo sin caos. Las características maduran a su propio ritmo."

### Principios Técnicos Destacados
1. **Desarrollo Paralelo**: Múltiples características simultáneamente
2. **Independencia de Ramas**: Sin interferencia entre características
3. **Integración Flexible**: Las características se terminan cuando están listas, no en orden
4. **Escalabilidad de Equipo**: Funciona para equipos de cualquier tamaño
5. **Cambio de Contexto**: Fácil cambiar entre características

### Puntos de Conversación
- Cómo develop sirve como la línea base común
- Por qué las características deberían ser pequeñas y enfocadas
- La capacidad de abandonar características sin afectar a otras
- Cómo esto previene cuellos de botella de "congelamiento de código"
- Dinámicas de equipos del mundo real con GitFlow

---

## VIDEO 4: Fusionando Características (30 segundos)

**Ver el video:** https://asciinema.org/a/tmiAQu2fzSlb9c9CwCbmWkJSh

### Arco Narrativo
**Fase de Integración** - Uniendo características

### Mensaje Clave
"GitFlow hace que la integración sea fluida. Las características se fusionan de vuelta a develop en cualquier orden, construyendo nuestro candidato de lanzamiento."

### Explicación del Video

"Es hora de integrar nuestras características. Terminamos la característica de bodega primero - GitFlow la fusiona limpiamente a develop. La rama feature desaparece, manteniendo nuestro repositorio ordenado."

"Ahora terminamos la característica de tostado. También se fusiona sin problemas. Porque ambas características se ramificaron del mismo commit de develop, y trabajaron en archivos diferentes, no hay conflictos."

"Mira este hermoso log de git: Un historial limpio y lineal mostrando la contribución de cada característica. Tres características - recolección de granos, perfiles de tostado, e inventario de bodega - todas integradas y probadas en develop."

"Nuestra rama develop ahora es un candidato de lanzamiento. Hemos demostrado que todas las características funcionan juntas. ¡Es hora de prepararse para producción!"

### Principios Técnicos Destacados
1. **Integración Secuencial**: Las características se fusionan una a la vez
2. **Resolución de Conflictos**: Las características aisladas reducen conflictos
3. **Merges Atómicos**: Cada característica es una unidad completa
4. **Historial Limpio**: Log de git lineal y legible
5. **Preparación de Lanzamiento**: Develop se convierte en el área de preparación

### Puntos de Conversación
- Por qué terminamos características una a la vez
- Cómo manejar conflictos de merge cuando sí ocurren
- La importancia de probar en develop antes del lanzamiento
- Cómo develop actúa como un ambiente de "staging"
- El valor de un historial limpio de git para debugging

---

## VIDEO 5: Flujo de Trabajo de Lanzamiento (35 segundos)

**Ver el video:** https://asciinema.org/a/xdYLwNHVNYo00dXlfP5kSobVW

### Arco Narrativo
**Fase de Despliegue** - Llevando código a producción

### Mensaje Clave
"Los lanzamientos son especiales: marcan la transición del desarrollo a la producción. GitFlow orquesta este proceso crítico."

### Explicación del Video

"Nuestras características están integradas y probadas en develop. Ahora creamos un lanzamiento: 'git flow release start 1.0.0'. Esto crea una rama de lanzamiento dedicada donde preparamos para producción."

"En la rama de lanzamiento, realizamos tareas específicas del lanzamiento: actualizamos números de versión, actualizamos el README con notas de lanzamiento, y hacemos cambios de documentación de último minuto. No hay nuevas características - solo pulido."

"Cuando terminamos el lanzamiento, mira la magia: GitFlow fusiona a main (nuestra rama de producción), crea una etiqueta git '1.0.0' para esta versión exacta, luego fusiona todo de vuelta a develop para que el trabajo futuro incluya estos cambios."

"Revisa el log de git: vemos el merge a main, la etiqueta de versión, y el back-merge a develop. Ambas ramas están ahora sincronizadas."

"¡El lanzamiento 1.0.0 está vivo! Nuestro sistema de seguimiento de café está en producción, rastreado, y listo para servir al Café Pura Vida."

### Principios Técnicos Destacados
1. **Ramas de Lanzamiento**: Preparación aislada para producción
2. **Etiquetado de Versiones**: Marcadores permanentes en el historial de git
3. **Merge Bidireccional**: Actualiza tanto main como develop
4. **Disciplina de Lanzamiento**: No hay nuevas características en ramas de lanzamiento
5. **Versionado Semántico**: Numeración clara de versiones

### Puntos de Conversación
- Por qué los lanzamientos necesitan su propia rama
- Qué pertenece en una rama de lanzamiento (solo pulido, no características)
- La importancia de etiquetas git para el seguimiento de versiones
- Por qué fusionamos de vuelta a develop (manteniendo ramas sincronizadas)
- Cómo regresar a versiones anteriores usando etiquetas
- Versionado semántico (Mayor.Menor.Parche)

---

## VIDEO 6: Flujo de Trabajo de Hotfix (40 segundos)

**Ver el video:** https://asciinema.org/a/moowklr2wgjUtnFw8nafl3rcY

### Arco Narrativo
**Fase de Emergencia** - Arreglo crítico de producción

### Mensaje Clave
"Los bugs de producción necesitan arreglos inmediatos. Los hotfixes omiten el flujo de trabajo normal para salvar el día, luego se integran en todos lados."

### Explicación del Video

"¡Alerta roja! Nuestro sistema de tostadoras en producción está aceptando temperaturas peligrosas. Necesitamos un hotfix inmediatamente. A diferencia de las características, los hotfixes se ramifican directamente desde main - el código de producción que está actualmente roto."

"En hotfix/validacion-temperatura-tostado, agregamos verificaciones críticas de temperatura: debe estar entre 180-240°C. Esto previene daño al equipo y asegura la calidad del café. Lo probamos rápidamente - tanto temperaturas válidas como inválidas."

"¡El arreglo funciona! Ahora 'git flow hotfix finish' hace algo especial: se fusiona a main, arreglando producción ahora mismo, crea una etiqueta de versión parche '1.0.1', luego se fusiona a develop para que el arreglo no se pierda en futuros lanzamientos."

"Mira nuestras etiquetas: 1.0.0 y 1.0.1. Cualquiera puede ver exactamente cuándo se desplegó este arreglo. Y porque se fusionó a ambas ramas, nuestro próximo lanzamiento incluirá esta validación crítica."

"¡Producción salvada! Los hotfixes son tu respuesta de emergencia: rápida, rastreada, y apropiadamente integrada donde sea que se necesite."

### Principios Técnicos Destacados
1. **Respuesta de Emergencia**: Camino rápido a producción
2. **Directo desde Producción**: Los hotfixes se ramifican desde main
3. **Integración Dual**: Se fusiona tanto a main como a develop
4. **Versionado de Parches**: Incrementa el número de parche (1.0.0 → 1.0.1)
5. **Sin Pérdidas**: Los arreglos no se pierden en el próximo lanzamiento
6. **Trazabilidad**: Historial completo de git de la emergencia

### Puntos de Conversación
- Cuándo usar hotfix vs característica regular
- Por qué los hotfixes se ramifican desde main, no desde develop
- La importancia de fusionar a ambas ramas
- Cómo prevenir que los hotfixes se conviertan en la norma
- La relación entre hotfixes y versionado semántico
- Probar hotfixes antes de desplegar
