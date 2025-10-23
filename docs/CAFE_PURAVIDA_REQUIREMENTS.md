# Café Pura Vida - Tickets del Sprint 1

## Objetivo del Sprint
Construir las bases de nuestro sistema de seguimiento de producción de café desde la finca hasta el cliente, asegurando 100% de trazabilidad de nuestro café costarricense natural y libre de artificiales.

- Features ~ prestaciones
- temáticas ~ objetivos

---

## TICKET #1: Recolección de Granos y Registro de Cosecha

**Prioridad:** Alta  
**Puntos de Historia:** 3  
**Asignado:** Ingeniero 1 (Equipo Productores)  
**Etiqueta:** `feature` `producers` `backend`

### Historia de Usuario
Como **coordinador de productores de café**, quiero **registrar cosechas de nuestros agricultores socios** para que **podamos rastrear el origen y calidad de cada lote de granos que recibimos**.

### Descripción
Implementar funcionalidad para registrar caficultores y registrar sus cosechas de granos. Este es el primer paso en nuestro sistema de trazabilidad de finca a taza.

### Criterios de Aceptación
- [ ] Puede registrar un nuevo agricultor con nombre, región, y tamaño de finca
- [ ] Puede registrar una cosecha con cantidad (kg), fecha, y nombre del agricultor
- [ ] Sistema automáticamente marca todas las cosechas como calidad "Premium"
- [ ] Sistema explícitamente rastrea que no se usan aditivos artificiales
- [ ] Función retorna registro de cosecha con todos los detalles
- [ ] Imprime mensaje de confirmación cuando se registra la cosecha

### Requerimientos Técnicos
- Agregar método `record_harvest()` a la clase `FarmerRegistry`
- Parámetros de entrada: farmer_name (string), beans_kg (float), harvest_date (string)
- Retornar diccionario con: farmer, quantity_kg, harvest_date, quality_grade, artificial_additives
- Validar que beans_kg es número positivo
- Establecer artificial_additives como None (¡nuestra garantía!)

### Escenarios de Prueba
```python
# Caso de prueba 1: Registrar cosecha válida
registry.record_harvest("José Rodríguez", 500.5, "2025-10-01")
# Esperado: Éxito con mensaje de confirmación

# Caso de prueba 2: Múltiples cosechas del mismo agricultor
registry.record_harvest("José Rodríguez", 300.0, "2025-10-08")
# Esperado: Ambas cosechas registradas independientemente
```

### Definición de Terminado
- [ ] Código comprometido con mensaje: `feat(producers): add harvest recording functionality`
- [ ] Código enviado a rama: `feature/bean-collection`
- [ ] Pull request creado a rama `develop`
- [ ] Código revisado por par
- [ ] Sin conflictos de merge con develop

### Notas
- Este es el punto de entrada de nuestra cadena de suministro
- Mejora futura: Agregar coordenadas GPS para ubicaciones de fincas
- Considerar agregar seguimiento de temporada de cosecha más adelante

---

## TICKET #2: Sistema de Perfiles de Tostado Natural

**Prioridad:** Alta  
**Puntos de Historia:** 5  
**Asignado:** Ingeniero 2 (Equipo Tostado)  
**Etiqueta:** `feature` `roasting` `backend`

### Historia de Usuario
Como **maestro tostador**, quiero **crear y gestionar lotes de tostado con diferentes perfiles** para que **podamos producir café de calidad consistente mientras mantenemos nuestra garantía de proceso natural**.

### Descripción
Desarrollar el sistema de perfiles de tostado que soporta múltiples niveles de tostado y asegura nuestro compromiso con el procesamiento natural sin saborizantes artificiales. Este sistema será usado diariamente por nuestra instalación de tostado en San José.

### Criterios de Aceptación
- [ ] Soporta 4 niveles de tostado: Light, Medium, Dark, French
- [ ] Puede crear un lote de tostado con cantidad de granos, nivel de tostado, y temperatura
- [ ] Sistema valida nivel de tostado contra valores permitidos
- [ ] Cada lote explícitamente rastrea natural_process=True y artificial_flavoring=False
- [ ] Sistema almacena todos los lotes para seguimiento histórico
- [ ] Imprime confirmación con detalles del tostado cuando se crea el lote
- [ ] Lanza error claro si se proporciona nivel de tostado inválido

### Requerimientos Técnicos
- Crear clase `RoastingProcess` en `src/roasting/roast_profiles.py`
- Constante de clase: `ROAST_LEVELS = ['Light', 'Medium', 'Dark', 'French']`
- Método: `create_roast_batch(beans_kg, roast_level, temperature)`
- Almacenar lotes en lista `self.roast_batches`
- Retornar diccionario de lote con todos los parámetros
- Temperatura en Celsius (entero)

### Reglas de Negocio
- Tostado Light: Típicamente 180-205°C
- Tostado Medium: Típicamente 210-220°C
- Tostado Dark: Típicamente 225-230°C
- Tostado French: Típicamente 235-240°C
- Todos los tostados usan solo proceso natural
- Cero saborizante artificial permitido (política de empresa)

### Escenarios de Prueba
```python
# Caso de prueba 1: Crear lote de tostado válido
roaster.create_roast_batch(100, "Medium", 215)
# Esperado: Lote creado exitosamente

# Caso de prueba 2: Nivel de tostado inválido
roaster.create_roast_batch(100, "SuperDark", 240)
# Esperado: ValueError con mensaje útil

# Caso de prueba 3: Múltiples lotes
roaster.create_roast_batch(50, "Light", 200)
roaster.create_roast_batch(75, "Dark", 228)
# Esperado: Ambos almacenados en lista roast_batches
```

### Definición de Terminado
- [ ] Código comprometido con mensaje: `feat(roasting): implement natural roasting profiles`
- [ ] Código enviado a rama: `feature/roasting-profiles`
- [ ] Pull request creado con descripción de niveles de tostado
- [ ] Manejo de errores para entradas inválidas probado
- [ ] Código revisado y aprobado

### Notas
- Futuro: Agregar duración de tiempo para cada tostado
- Futuro: Rastrear consumo de energía para reporte de sustentabilidad
- Considerar agregar notas de perfil de aroma

---

## TICKET #3: Gestión de Inventario de Bodega

**Prioridad:** Alta  
**Puntos de Historia:** 5  
**Asignado:** Ingeniero 3 (Equipo Bodega)  
**Etiqueta:** `feature` `warehouse` `backend`

### Historia de Usuario
Como **gerente de bodega**, quiero **rastrear inventario de café tostado con IDs de lote** para que **podamos mantener niveles óptimos de stock y asegurar frescura del producto sin preservantes**.

### Descripción
Construir un sistema de gestión de inventario para recibir café tostado de la instalación de tostado, almacenarlo en condiciones de temperatura controlada, y proporcionar disponibilidad de stock en tiempo real. Este sistema enfatiza nuestro enfoque natural de almacenamiento sin preservantes químicos.

### Criterios de Aceptación
- [ ] Puede recibir café tostado con ID de lote, nivel de tostado, y cantidad
- [ ] Sistema rastrea ubicación de almacenamiento como "Área de temperatura controlada"
- [ ] Explícitamente marca preservantes como None (¡100% natural!)
- [ ] Puede manejar múltiples entradas por ID de lote
- [ ] Proporciona método para calcular stock total disponible a través de todos los lotes
- [ ] Imprime confirmación cuando se recibe café
- [ ] Retorna entrada de inventario con todos los detalles de seguimiento

### Requerimientos Técnicos
- Crear clase `WarehouseInventory` en `src/warehouse/inventory.py`
- Usar diccionario para inventario: `{batch_id: [lista de entradas]}`
- Método: `receive_roasted_coffee(batch_id, roast_level, quantity_kg)`
- Método: `get_available_stock()` retorna kg total a través de todos los lotes
- Cada entrada incluye: roast_level, quantity_kg, storage_location, preservatives

### Ejemplo de Estructura de Datos
```python
inventory = {
    'BATCH-001': [
        {
            'roast_level': 'Medium',
            'quantity_kg': 100,
            'storage_location': 'Área de temperatura controlada',
            'preservatives': None
        }
    ]
}
```

### Escenarios de Prueba
```python
# Caso de prueba 1: Recibir primer lote
warehouse.receive_roasted_coffee("BATCH-001", "Medium", 100)
# Esperado: Entrada creada, confirmación impresa

# Caso de prueba 2: Agregar a lote existente
warehouse.receive_roasted_coffee("BATCH-001", "Medium", 50)
# Esperado: Segunda entrada agregada al mismo lote

# Caso de prueba 3: Calcular stock total
warehouse.receive_roasted_coffee("BATCH-001", "Medium", 100)
warehouse.receive_roasted_coffee("BATCH-002", "Dark", 75)
total = warehouse.get_available_stock()
# Esperado: 175kg total

# Caso de prueba 4: Bodega vacía
new_warehouse = WarehouseInventory()
total = new_warehouse.get_available_stock()
# Esperado: 0kg
```

### Definición de Terminado
- [ ] Código comprometido con mensaje: `feat(warehouse): add inventory management system`
- [ ] Código enviado a rama: `feature/warehouse-inventory`
- [ ] Pull request creado con estructura de inventario explicada
- [ ] Lógica de cálculo de stock probada con múltiples escenarios
- [ ] Código revisado y fusionado

### Notas
- Futuro: Agregar seguimiento de fecha de vencimiento (frescura del café)
- Futuro: Integrar con lógica FIFO (Primero en Entrar, Primero en Salir)
- Considerar agregar alertas de stock bajo
- Podría necesitar integración de código de barras/QR más adelante

---

## TICKET #4: Sistema de Gestión de Órdenes de Venta

**Prioridad:** Alta  
**Puntos de Historia:** 5  
**Asignado:** Ingeniero 4 (Equipo Ventas)  
**Etiqueta:** `feature` `sales` `backend`

### Historia de Usuario
Como **representante de ventas**, quiero **crear y gestionar órdenes de clientes** para que **podamos cumplir eficientemente con las órdenes mientras comunicamos nuestra garantía de ingredientes naturales a cada cliente**.

### Descripción
Implementar el sistema de gestión de órdenes que maneja órdenes de clientes desde la creación hasta el envío. Cada orden debe incluir la garantía de nuestra empresa de 100% ingredientes naturales sin aditivos artificiales, reforzando nuestra promesa de marca.

### Criterios de Aceptación
- [ ] Puede crear nueva orden con nombre de cliente, nivel de tostado, y cantidad
- [ ] Sistema auto-genera IDs únicos de orden comenzando desde 1000
- [ ] Cada orden incluye texto de garantía "100% Natural - Sin Ingredientes Artificiales"
- [ ] Órdenes comienzan con estado "Pending"
- [ ] Puede actualizar estado de orden a "Shipped"
- [ ] Imprime confirmación cuando se crea orden
- [ ] Imprime notificación de envío cuando se envía orden
- [ ] Retorna objeto de orden con todos los detalles

### Requerimientos Técnicos
- Crear clase `OrderManagement` en `src/sales/orders.py`
- Inicializar con lista de órdenes vacía y order_id comenzando en 1000
- Método: `create_order(customer_name, roast_level, quantity_kg)`
- Método: `ship_order(order_id)` cambia estado y retorna orden actualizada
- Auto-incrementar order_id después de cada orden
- Retornar None si order_id no se encuentra en ship_order

### Estructura del Objeto Orden
```python
{
    'order_id': 1000,
    'customer': 'Nombre del Cliente',
    'roast_level': 'Medium',
    'quantity_kg': 5.0,
    'status': 'Pending',  # o 'Shipped'
    'guarantee': '100% Natural - Sin Ingredientes Artificiales'
}
```

### Escenarios de Prueba
```python
# Caso de prueba 1: Crear primera orden
order = orders.create_order("Café Britt", "Medium", 50)
# Esperado: Order ID 1000, estado Pending

# Caso de prueba 2: Crear múltiples órdenes
order1 = orders.create_order("Cliente A", "Light", 25)
order2 = orders.create_order("Cliente B", "Dark", 30)
# Esperado: Order IDs 1001 y 1002

# Caso de prueba 3: Enviar una orden
orders.create_order("Cliente C", "Medium", 10)
result = orders.ship_order(1003)
# Esperado: Estado cambiado a "Shipped", mensaje de confirmación

# Caso de prueba 4: Enviar orden inexistente
result = orders.ship_order(9999)
# Esperado: Retorna None

# Caso de prueba 5: Verificar garantía en todas las órdenes
order = orders.create_order("Cliente de Prueba", "French", 5)
assert "100% Natural" in order['guarantee']
# Esperado: Texto de garantía presente
```

### Reglas de Negocio
- ID de orden debe ser único y secuencial
- Todas las órdenes incluyen nuestra garantía de ingredientes naturales
- Clientes pueden ordenar cualquier nivel de tostado de nuestro catálogo
- Orden mínima: 1kg (no se aplica en MVP, pero documentar para el futuro)
- Flujo de estado: Pending → Shipped (futuro: agregar Processing, Delivered)

### Definición de Terminado
- [ ] Código comprometido con mensaje: `feat(sales): implement order management system`
- [ ] Código enviado a rama: `feature/sales-orders`
- [ ] Pull request creado con ciclo de vida de orden explicado
- [ ] Todos los escenarios de prueba pasan
- [ ] Casos extremos manejados (order_id inválido)
- [ ] Código revisado y aprobado

### Notas
- Futuro: Agregar fechas de orden (created_at, shipped_at)
- Futuro: Integrar con inventario de bodega para validación de stock
- Futuro: Agregar información de contacto del cliente
- Considerar seguimiento de estado de pago más adelante
- Podría necesitar integración con transportistas

---

## TICKET #5: Documentación del Proyecto y Configuración

**Prioridad:** Media  
**Puntos de Historia:** 2  
**Asignado:** Cualquier miembro del equipo  
**Etiqueta:** `documentation` `setup`

### Historia de Usuario
Como **nuevo desarrollador uniéndose al equipo**, quiero **tener instrucciones claras de configuración y uso** para que **pueda comenzar rápidamente a contribuir al sistema Café Pura Vida**.

### Descripción
Crear documentación completa para el proyecto incluyendo instrucciones de configuración, ejemplos de uso, y nuestros estándares de flujo de trabajo GitFlow. Esto asegura que el equipo tenga una sola fuente de verdad.

### Criterios de Aceptación
- [ ] README.md incluye descripción del proyecto y misión
- [ ] Instrucciones de instalación son claras y paso a paso
- [ ] Ejemplos de uso para cada módulo (producers, roasting, warehouse, sales)
- [ ] Flujo de trabajo GitFlow documentado con convenciones de nomenclatura de ramas
- [ ] Estándares de mensajes de commit explicados con ejemplos
- [ ] Pautas de contribución incluidas
- [ ] Información de licencia agregada (MIT o licencia de empresa)

### Secciones a Incluir
1. **Acerca de Café Pura Vida** - Misión y valores de la empresa
2. **Instalación** - Cómo clonar y configurar localmente
3. **Uso** - Ejemplos de código para cada módulo
4. **Flujo de Trabajo de Desarrollo** - Nuestro proceso GitFlow
5. **Estándares de Commit** - Formato de commits convencionales
6. **Contribuir** - Cómo enviar PRs
7. **Pruebas** - Cómo ejecutar pruebas (preparar para el futuro)
8. **Contacto** - Cómo contactar al equipo

### Ejemplo de Sección de Uso
```markdown
## Ejemplos de Uso

### Registrar un Caficultor
```python
from src.producers.farmer_registry import FarmerRegistry

registry = FarmerRegistry()
farmer = registry.register_farmer(
    name="María Pérez",
    region="Tarrazú",
    farm_size=5.5
)
```

### Definición de Terminado
- [ ] README.md es completo y bien formateado
- [ ] Código comprometido con mensaje: `docs: add comprehensive project documentation`
- [ ] Enviado a rama: `docs/project-setup`
- [ ] Todos los miembros del equipo han revisado
- [ ] Fusionado a develop

---

## TICKET #6: Validación de Temperatura para Control de Calidad

**Prioridad:** Media  
**Puntos de Historia:** 2  
**Asignado:** Cualquier miembro del equipo  
**Etiqueta:** `bugfix` `roasting` `quality-control`

### Historia de Usuario
Como **gerente de control de calidad**, quiero **asegurar que las temperaturas de tostado estén dentro de rangos seguros** para que **mantengamos calidad consistente del café y prevengamos daños al equipo**.

### Descripción
Agregar validación al sistema de tostado para asegurar que las temperaturas estén dentro de rangos aceptables (180-240°C). Esto previene tanto el sub-tostado como el sobre-tostado, y protege nuestro equipo de operar fuera de parámetros seguros.

### Criterios de Aceptación
- [ ] Temperaturas por debajo de 180°C son rechazadas con mensaje de error claro
- [ ] Temperaturas por encima de 240°C son rechazadas con mensaje de error claro
- [ ] Mensaje de error indica rango de temperatura válido
- [ ] Temperaturas válidas (180-240°C) son aceptadas normalmente
- [ ] Validación ocurre antes de que se cree el lote

### Requerimientos Técnicos
- Agregar validación al método `create_roast_batch()` en clase `RoastingProcess`
- Verificar temperatura al inicio del método
- Lanzar `ValueError` con mensaje: "Temperature must be between 180-240°C for quality control"
- Solo proceder con creación de lote si temperatura es válida

### Ubicación del Código
Archivo: `src/roasting/roast_profiles.py`  
Método: `create_roast_batch()`  
Agregar al inicio del método, antes de creación del diccionario de lote

### Escenarios de Prueba
```python
# Caso de prueba 1: Temperatura muy baja
roaster.create_roast_batch(100, "Light", 150)
# Esperado: ValueError lanzado

# Caso de prueba 2: Temperatura muy alta
roaster.create_roast_batch(100, "French", 250)
# Esperado: ValueError lanzado

# Caso de prueba 3: Temperatura mínima válida
roaster.create_roast_batch(100, "Light", 180)
# Esperado: Éxito

# Caso de prueba 4: Temperatura máxima válida
roaster.create_roast_batch(100, "French", 240)
# Esperado: Éxito

# Caso de prueba 5: Temperatura de rango medio
roaster.create_roast_batch(100, "Medium", 215)
# Esperado: Éxito
```

### Definición de Terminado
- [ ] Código comprometido con mensaje: `fix(roasting): add temperature validation for quality control`
- [ ] Código enviado a rama: `fix/roast-temperature-validation`
- [ ] Pull request creado con explicación de rangos de temperatura
- [ ] Todos los escenarios de prueba validados
- [ ] Código revisado y aprobado
- [ ] Fusionado a develop

### Notas
- Rangos de temperatura de tostado están basados en estándares de la industria
- Futuro: Agregar rango de advertencia (ej. 175-180°C alerta amarilla)
- Considerar registrar violaciones de temperatura para análisis
- Podría necesitar diferentes rangos para diferentes tipos de granos

---

## TICKET #7: Configuración Inicial del Repositorio Git

**Prioridad:** Crítica  
**Puntos de Historia:** 1  
**Asignado:** Jimmy (Líder Técnico)  
**Etiqueta:** `setup` `infrastructure`

### Historia de Usuario
Como **líder técnico**, quiero **configurar el repositorio Git con estructura apropiada** para que **el equipo pueda comenzar desarrollo usando mejores prácticas de GitFlow**.

### Descripción
Inicializar el repositorio Git de Café Pura Vida en GitHub con estructura de ramas apropiada, archivos iniciales, y README. Esto es un prerrequisito para todo otro trabajo de desarrollo.

### Criterios de Aceptación
- [ ] Repositorio público de GitHub creado: `cafe-pura-vida`
- [ ] Rama main existe y está protegida
- [ ] Rama develop existe y está configurada como predeterminada para PRs
- [ ] README inicial con descripción del proyecto
- [ ] Estructura del proyecto creada con carpetas src
- [ ] Todos los archivos comprometidos y enviados
- [ ] URL del repositorio compartida con el equipo

### Tareas
1. Crear repositorio en GitHub (público)
2. Inicializar con README
3. Crear estructura del proyecto (carpetas producers, roasting, warehouse, sales)
4. Crear rama develop
5. Agregar archivos Python iniciales con clases básicas
6. Crear .gitignore para proyectos Python
7. Enviar tanto ramas main como develop

### Estructura del Repositorio
```
cafe-pura-vida/
├── README.md
├── requirements.txt
├── .gitignore
└── src/
    ├── producers/
    │   └── farmer_registry.py
    ├── roasting/
    │   └── roast_profiles.py
    ├── warehouse/
    │   └── inventory.py
    └── sales/
        └── orders.py
```

### Definición de Terminado
- [ ] Repositorio accesible en: github.com/[username]/cafe-pura-vida
- [ ] Tanto ramas main como develop existen
- [ ] Estructura inicial comprometida
- [ ] Miembros del equipo pueden clonar repositorio
- [ ] Configuración documentada en README

### Notas
- Mantener repositorio público para propósitos de aprendizaje
- Puede ser hecho privado más adelante si es necesario
- Considerar agregar reglas de protección de ramas después de configuración inicial

---

## Resumen del Sprint

**Puntos Totales de Historia:** 23  
**Duración del Sprint:** 1 sesión (aprendizaje práctico)  
**Tamaño del Equipo:** 4 ingenieros + 1 líder técnico

### Distribución de Tickets
- **Ingeniero 1:** Ticket #1 (Productores) - 3 puntos
- **Ingeniero 2:** Ticket #2 (Tostado) - 5 puntos
- **Ingeniero 3:** Ticket #3 (Bodega) - 5 puntos
- **Ingeniero 4:** Ticket #4 (Ventas) - 5 puntos
- **Cualquier Ingeniero:** Ticket #5 (Docs) - 2 puntos (bonus)
- **Cualquier Ingeniero:** Ticket #6 (Arreglo Calidad) - 2 puntos (bonus)
- **Jimmy (Líder):** Ticket #7 (Configuración) - 1 punto (pre-sesión)

### Etiquetas Usadas
- `feature` - Nueva funcionalidad
- `bugfix` - Arreglos de errores
- `documentation` - Docs y guías
- `setup` - Infraestructura y configuración
- `backend` - Código backend
- `quality-control` - Aseguramiento de calidad
- Etiquetas de módulo: `producers`, `roasting`, `warehouse`, `sales`

---

## Definición de Listo (para todos los tickets)
- [ ] Historia de usuario es clara y comprensible
- [ ] Criterios de aceptación están definidos
- [ ] Requerimientos técnicos están especificados
- [ ] Dependencias están identificadas
- [ ] Asignado está identificado

## Definición de Terminado (para todos los tickets)
- [ ] Código está escrito y probado
- [ ] Mensaje de commit convencional usado
- [ ] Código enviado a rama feature/fix
- [ ] Pull request creado a develop
- [ ] Código revisado por al menos un par
- [ ] PR aprobado y fusionado a develop
- [ ] Sin conflictos de merge
