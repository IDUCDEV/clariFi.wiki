# Épica 02: Registro de Transacciones

## Información General

**Identificador:** E02-TRANSACCIONES  
**Prioridad:** POR DEFINIR
**Estimación:** POR DEFINIR
**Sprint:** POR DEFINIR
**Dependencias:** E01-ONBOARDING-AUTH, Cuentas básicas  

## Descripción

Como **usuario de la aplicación PFM**, quiero poder **registrar, editar, eliminar y visualizar mis transacciones financieras** (ingresos, gastos y transferencias), incluyendo la capacidad de crear **transacciones recurrentes**, para **mantener un control detallado y automatizado de mis finanzas personales**.

Esta épica es el core funcional de la aplicación, permitiendo el CRUD completo de transacciones con categorización, recurrencias y validaciones robustas.

---

## Definition of Ready (DoR)

### Criterios de Aceptación de la Épica
- [ ] **Esquema de base de datos** para transacciones, cuentas y categorías completado
- [ ] **Wireframes y mockups** de todas las pantallas de transacciones aprobados
- [ ] **Lógica de negocio** para manejo de saldos y conversiones documentada
- [ ] **Categorías predeterminadas** definidas (gastos e ingresos)
- [ ] **Reglas de recurrencia** especificadas (diario, semanal, mensual, anual)
- [ ] **Validaciones de datos** documentadas (montos, fechas, categorías)
- [ ] **Manejo de múltiples monedas** especificado

### Criterios Técnicos
- [ ] **APIs de Supabase** para CRUD de transacciones definidas
- [ ] **Modelos de datos** para Transaction, Account, Category creados
- [ ] **ViewModels** y services planificados
- [ ] **Scheduler/cron jobs** para transacciones recurrentes diseñado
- [ ] **Triggers de base de datos** para actualización de saldos especificados

### Criterios de Negocio
- [ ] **Tipos de transacción** definidos (expense, income, transfer)
- [ ] **Categorías estándar** aprobadas por negocio
- [ ] **Límites de monto** establecidos por tipo de usuario
- [ ] **Reglas de auditoría** para modificaciones especificadas

---

## Definition of Done (DoD)

### Funcionalidad Completada
- [ ] **CRUD completo** de transacciones (Create, Read, Update, Delete)
- [ ] **Listado de transacciones** con paginación y filtros
- [ ] **Formulario de nueva transacción** con validaciones
- [ ] **Edición y eliminación** de transacciones existentes
- [ ] **Categorización automática** y manual funcional
- [ ] **Transacciones recurrentes** con generación automática
- [ ] **Actualización automática de saldos** en cuentas
- [ ] **Manejo de transferencias** entre cuentas

### Calidad y Testing
- [ ] **Tests unitarios** escritos y pasando (cobertura >85%)
- [ ] **Tests de integración** para todos los endpoints
- [ ] **Tests de UI** para flujos principales
- [ ] **Tests de regresión** para transacciones recurrentes
- [ ] **Performance testing** para listas grandes de transacciones

### Seguridad y Validación
- [ ] **Validación de montos** (no negativos, límites máximos)
- [ ] **Validación de fechas** (no futuras para gastos/ingresos)
- [ ] **Autorización de usuario** para todas las operaciones
- [ ] **Auditoría de cambios** implementada
- [ ] **Prevención de duplicados** accidentales

### Documentación y Entrega
- [ ] **API documentation** actualizada
- [ ] **Código revisado** por al menos 2 desarrolladores
- [ ] **Manual de usuario** para funciones principales
- [ ] **Deploy en staging** exitoso
- [ ] **Demo funcional** lista

---

## Historias de Usuario

### HU-02.1: Agregar Nueva Transacción
**Como** usuario  
**Quiero** registrar un gasto o ingreso con categoría, monto, fecha y notas  
**Para** llevar un control detallado de mis finanzas  

#### Criterios de Aceptación:
- [ ] Formulario con campos: tipo (gasto/ingreso), monto, categoría, cuenta, fecha, nota
- [ ] Lista desplegable de categorías filtradas por tipo de transacción
- [ ] Lista desplegable de cuentas del usuario
- [ ] Validación de monto mayor a 0
- [ ] Fecha por defecto es hoy, pero puede modificarse
- [ ] Campo nota opcional con límite de caracteres
- [ ] Botón guardar actualiza saldo de cuenta automáticamente
- [ ] Confirmación visual de transacción guardada

**Estimación:** 8 Story Points  
**Prioridad:** Alta  

---

### HU-02.2: Visualizar Lista de Transacciones
**Como** usuario  
**Quiero** ver un listado de mis transacciones recientes  
**Para** revisar mi actividad financiera  

#### Criterios de Aceptación:
- [ ] Lista ordenada por fecha (más recientes primero)
- [ ] Cada item muestra: fecha, descripción/categoría, monto, cuenta
- [ ] Iconos diferenciados para ingresos (verde) y gastos (rojo)
- [ ] Paginación o scroll infinito para listas grandes
- [ ] Filtros por: fecha, categoría, cuenta, tipo de transacción
- [ ] Búsqueda por texto en notas/descripción
- [ ] Pull-to-refresh para actualizar datos
- [ ] Tap en item abre detalle/edición

**Estimación:** POR DEFINIR 
**Prioridad:** POR DEFINIR 

---

### HU-02.3: Editar Transacción Existente
**Como** usuario  
**Quiero** modificar una transacción ya registrada  
**Para** corregir errores o actualizar información  

#### Criterios de Aceptación:
- [ ] Formulario pre-llenado con datos actuales
- [ ] Permitir modificar todos los campos excepto ID
- [ ] Validaciones iguales que en creación
- [ ] Actualización automática de saldos de cuentas afectadas
- [ ] Confirmación antes de guardar cambios
- [ ] Auditoría de cambios (quién/cuándo modificó)
- [ ] Manejo especial si es transacción recurrente (aplicar a todas o solo una)

**Estimación:** POR DEFINIR 
**Prioridad:** POR DEFINIR 

---

### HU-02.4: Eliminar Transacción
**Como** usuario  
**Quiero** eliminar una transacción registrada por error  
**Para** mantener mis registros financieros precisos  

#### Criterios de Aceptación:
- [ ] Botón eliminar en vista de detalle
- [ ] Confirmación obligatoria antes de eliminar
- [ ] Actualización automática de saldo de cuenta
- [ ] Soft delete con posibilidad de recuperación (opcional)
- [ ] No permitir eliminar si afecta integridad de datos
- [ ] Manejo especial para transacciones recurrentes
- [ ] Log de eliminación para auditoría

**Estimación:** POR DEFINIR 
**Prioridad:** POR DEFINIR 

---

### HU-02.5: Crear Transacción Recurrente
**Como** usuario  
**Quiero** marcar una transacción como recurrente (mensual, semanal, etc.)  
**Para** automatizar transacciones regulares como salarios o gastos fijos  

#### Criterios de Aceptación:
- [ ] Checkbox "Transacción recurrente" en formulario
- [ ] Selector de frecuencia: diario, semanal, mensual, anual
- [ ] Campo de fecha de fin opcional
- [ ] Generación automática de transacciones futuras
- [ ] Vista especial para gestionar recurrencias activas
- [ ] Posibilidad de pausar/reanudar recurrencia
- [ ] Notificación cuando se crea transacción automática
- [ ] Editar recurrencia afecta solo futuras transacciones

**Estimación:** POR DEFINIR 
**Prioridad:** POR DEFINIR 

---

### HU-02.6: Transferencias entre Cuentas
**Como** usuario  
**Quiero** registrar transferencias de dinero entre mis cuentas  
**Para** reflejar movimientos internos sin afectar mi patrimonio total  

#### Criterios de Aceptación:
- [ ] Formulario específico para transferencias
- [ ] Selección de cuenta origen y cuenta destino
- [ ] Monto debe ser restado de origen y sumado a destino
- [ ] No debe afectar categorías de gastos/ingresos
- [ ] Validación de saldo suficiente en cuenta origen
- [ ] Manejo de conversión de monedas si las cuentas son diferentes
- [ ] Crear dos transacciones vinculadas (débito y crédito)
- [ ] Visualización especial en listado (icono de transferencia)

**Estimación:** POR DEFINIR  
**Prioridad:** POR DEFINIR 

---

## Tareas Técnicas

### Backend/Database
- [ ] Crear tabla `transactions` con todas las columnas especificadas
- [ ] Implementar triggers para actualización automática de saldos
- [ ] Crear función para manejo de transferencias (transacción atómica)
- [ ] Implementar Edge Function para generación de transacciones recurrentes
- [ ] Configurar políticas RLS para transacciones
- [ ] Crear índices para consultas optimizadas (user_id, date, category_id)

### Frontend/UI
- [ ] Pantalla principal de listado con filtros
- [ ] Formulario de nueva transacción con validaciones
- [ ] Pantalla de detalle/edición de transacción
- [ ] Componente de selector de categorías
- [ ] Componente de selector de cuentas
- [ ] Modal de confirmación para eliminaciones
- [ ] Pantalla de gestión de recurrencias

### Services/Logic
- [ ] TransactionService con métodos CRUD
- [ ] CategoryService para gestión de categorías
- [ ] RecurrenceService para transacciones automáticas
- [ ] BalanceService para cálculos de saldos
- [ ] TransactionViewModel con Provider
- [ ] Validadores para formularios

### Testing
- [ ] Tests unitarios para todos los services
- [ ] Tests de integración para APIs
- [ ] Tests de UI para flujos principales
- [ ] Tests de performance para listas grandes
- [ ] Tests específicos para transacciones recurrentes

---

## Riesgos y Mitigaciones

| Riesgo | Impacto | Probabilidad | Mitigación |
|--------|---------|--------------|------------|
| Inconsistencia en saldos de cuentas | Alto | Media | Implementar transacciones atómicas y triggers |
| Performance con muchas transacciones | Alto | Alta | Paginación, índices y cache inteligente |
| Errores en transacciones recurrentes | Medio | Media | Testing exhaustivo y rollback automático |
| Concurrencia en modificaciones | Medio | Baja | Optimistic locking y versionado |
| Problemas de conversión de monedas | Medio | Media | Validaciones estrictas y APIs confiables |

---

## Reglas de Negocio Específicas

### Actualización de Saldos
- **Gastos:** Restan del saldo de la cuenta (`balance -= amount`)
- **Ingresos:** Suman al saldo de la cuenta (`balance += amount`)
- **Transferencias:** Operación atómica (restar de origen, sumar a destino)

### Transacciones Recurrentes
- Se generan **automáticamente** según la frecuencia configurada
- La **fecha de fin** es opcional (sin fin si no se especifica)
- Se pueden **pausar temporalmente** sin eliminar la regla
- **Modificar** una recurrencia solo afecta transacciones futuras

### Validaciones
- **Monto mínimo:** $0.01 en cualquier moneda
- **Monto máximo:** Configurable por tipo de usuario
- **Fecha máxima:** No más de 1 año en el futuro
- **Transferencias:** Saldo suficiente en cuenta origen obligatorio

### Categorización
- **Categorías predeterminadas** creadas automáticamente para nuevos usuarios
- **Categorías personalizadas** permitidas sin límite
- **Soft delete** de categorías (mantener historial)

---

## Métricas de Éxito

- **Tiempo promedio** para registrar transacción < 30 segundos
- **Precisión de saldos** 100% (sin discrepancias)
- **Adopción de recurrencias** > 40% de usuarios activos
- **Performance de listado** < 2 segundos para cargar 100 transacciones
- **Tasa de error** en transacciones < 0.1%

---

## Notas Adicionales

### Consideraciones de UX
- **Formulario inteligente** que recuerda últimas selecciones del usuario
- **Categorización automática** basada en patrones de uso
- **Shortcuts** para transacciones frecuentes
- **Offline support** básico para consultas

### Preparación para Futuras Features
- **Geolocalización** de transacciones (campo opcional)
- **Reconocimiento de recibos** con OCR
- **Importación desde CSV/bancos**
- **Tags adicionales** y metadata flexible