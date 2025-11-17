# Épica 04: Presupuestos y Alertas

## Información General

**Identificador:** E04-PRESUPUESTOS-ALERTAS  
**Prioridad:** POR DEFINIR 
**Estimación:** POR DEFINIR 
**Sprint:** POR DEFINIR   
**Dependencias:** E02-TRANSACCIONES, E03-CUENTAS-SALDOS  

## Descripción

Como **usuario de la aplicación PFM**, quiero poder **establecer presupuestos mensuales por categoría o globales**, **monitorear mi progreso de gastos en tiempo real**, y **recibir alertas automáticas cuando me acerque o supere los límites establecidos**, para **mantener control sobre mis gastos y cumplir mis metas financieras**.

Esta épica implementa el sistema de control preventivo que ayuda a los usuarios a gestionar sus gastos de forma proactiva.

---

## Definition of Ready (DoR)

### Criterios de Aceptación de la Épica
- [ ] **Esquema de base de datos** para budgets y notifications completado
- [ ] **Tipos de presupuesto** definidos (por categoría, global, por cuenta)
- [ ] **Períodos soportados** especificados (mensual, semanal, anual)
- [ ] **Umbrales de alerta** definidos (porcentajes estándar: 50%, 80%, 100%)
- [ ] **Tipos de notificación** especificados (in-app, push, email)
- [ ] **Lógica de cálculo** de progreso documentada
- [ ] **Reglas de reset** de presupuestos por período

### Criterios Técnicos
- [ ] **Modelos Budget y Notification** definidos
- [ ] **Scheduler/cron jobs** para verificación de presupuestos diseñado
- [ ] **API de notificaciones** planificada (FCM para push)
- [ ] **Triggers de base de datos** para verificación automática
- [ ] **Cálculos agregados** optimizados para performance

### Criterios de Negocio
- [ ] **Límites de presupuesto** por tipo de usuario definidos
- [ ] **Frecuencia de verificación** de alertas establecida
- [ ] **Plantillas de presupuesto** predefinidas aprobadas
- [ ] **Reglas de herencia** para presupuestos recurrentes

---

## Definition of Done (DoD)

### Funcionalidad Completada
- [ ] **CRUD completo** de presupuestos
- [ ] **Configuración de alertas** por umbral personalizable
- [ ] **Cálculo automático** de progreso vs presupuesto
- [ ] **Sistema de notificaciones** in-app funcional
- [ ] **Dashboard de presupuestos** con visualización de progreso
- [ ] **Alertas automáticas** cuando se superan umbrales
- [ ] **Histórico de cumplimiento** de presupuestos
- [ ] **Reset automático** de presupuestos por período

### Calidad y Testing
- [ ] **Tests unitarios** escritos y pasando (cobertura >85%)
- [ ] **Tests de integración** para cálculos de presupuesto
- [ ] **Tests de notificaciones** automatizados
- [ ] **Tests de performance** para cálculos en tiempo real
- [ ] **Tests de regresión** para alertas automáticas

### Seguridad y Validación
- [ ] **Validación de montos** de presupuesto
- [ ] **Autorización** para todas las operaciones
- [ ] **Rate limiting** en generación de notificaciones
- [ ] **Prevención de spam** de alertas

### Documentación y Entrega
- [ ] **Documentación de API** actualizada
- [ ] **Manual de configuración** de notificaciones
- [ ] **Guía de usuario** para presupuestos
- [ ] **Deploy en staging** exitoso

---

## Historias de Usuario

### HU-04.1: Crear Presupuesto Mensual
**Como** usuario  
**Quiero** establecer un presupuesto mensual para una categoría específica  
**Para** controlar mis gastos en esa área  

#### Criterios de Aceptación:
- [ ] Formulario con campos: nombre, categoría, monto, período, fecha inicio/fin
- [ ] Lista desplegable de categorías existentes + opción "Presupuesto Global"
- [ ] Selector de período: mensual, semanal, anual (mensual por defecto)
- [ ] Validación de monto mayor a 0
- [ ] Opción de configurar umbral de alerta (50%, 80%, 90%, 100%)
- [ ] Fecha de inicio por defecto es inicio del mes actual
- [ ] Confirmación visual de presupuesto creado
- [ ] Cálculo inmediato de progreso actual

**Estimación:** POR DEFINIR   
**Prioridad:** POR DEFINIR 

---

### HU-04.2: Dashboard de Presupuestos
**Como** usuario  
**Quiero** ver todos mis presupuestos activos con su progreso actual  
**Para** monitorear mi situación financiera de un vistazo  

#### Criterios de Aceptación:
- [ ] Lista de todos los presupuestos activos del usuario
- [ ] Cada presupuesto muestra: nombre, monto, gastado, restante, % progreso
- [ ] Barra de progreso visual con colores (verde, amarillo, rojo)
- [ ] Indicadores de estado: dentro del presupuesto, cerca del límite, excedido
- [ ] Filtros por: período, categoría, estado
- [ ] Resumen global: total presupuestado vs total gastado
- [ ] Actualización en tiempo real al registrar transacciones
- [ ] Acceso rápido para editar/eliminar presupuestos

**Estimación:** POR DEFINIR 
**Prioridad:** POR DEFINIR 

---

### HU-04.3: Alertas Automáticas de Presupuesto
**Como** usuario  
**Quiero** recibir notificaciones cuando me acerque al límite de un presupuesto  
**Para** tomar decisiones informadas antes de excederme  

#### Criterios de Aceptación:
- [ ] Notificación in-app cuando se alcanza 80% del presupuesto
- [ ] Notificación push cuando se alcanza 90% del presupuesto
- [ ] Notificación crítica cuando se supera 100% del presupuesto
- [ ] Configuración personalizable de umbrales por presupuesto
- [ ] Evitar spam: máximo 1 notificación por umbral por día
- [ ] Notificaciones incluyen: categoría, monto gastado, monto restante
- [ ] Acción rápida desde notificación para ver detalles
- [ ] Opción de desactivar alertas por presupuesto específico

**Estimación:** POR DEFINIR   
**Prioridad:** POR DEFINIR 

---

### HU-04.4: Editar Presupuesto Existente
**Como** usuario  
**Quiero** modificar un presupuesto ya creado  
**Para** ajustarlo según cambios en mis circunstancias  

#### Criterios de Aceptación:
- [ ] Formulario pre-llenado con datos actuales
- [ ] Permitir cambiar: monto, umbral de alerta, período
- [ ] NO permitir cambiar categoría (crear nuevo presupuesto)
- [ ] Validaciones iguales que en creación
- [ ] Recálculo automático de progreso tras modificación
- [ ] Histórico de cambios para auditoría
- [ ] Confirmación antes de guardar cambios importantes
- [ ] Actualización inmediata en dashboard

**Estimación:** POR DEFINIR 
**Prioridad:** POR DEFINIR 

---

### HU-04.5: Histórico de Cumplimiento
**Como** usuario  
**Quiero** ver mi historial de cumplimiento de presupuestos pasados  
**Para** analizar mis patrones de gasto y mejorar mi planificación  

#### Criterios de Aceptación:
- [ ] Vista de presupuestos completados (períodos pasados)
- [ ] Cada registro muestra: período, presupuesto, gastado, % cumplimiento
- [ ] Indicadores visuales: cumplido (verde), excedido (rojo)
- [ ] Filtros por: categoría, período, año
- [ ] Estadísticas generales: % promedio de cumplimiento
- [ ] Gráfico de tendencia de cumplimiento (opcional)
- [ ] Exportación de histórico (integración futura con exportes)
- [ ] Comparación mes a mes para misma categoría

**Estimación:** POR DEFINIR 
**Prioridad:** POR DEFINIR 

---

### HU-04.6: Plantillas de Presupuesto
**Como** usuario  
**Quiero** usar plantillas predefinidas de presupuestos comunes  
**Para** configurar rápidamente mis presupuestos sin empezar de cero  

#### Criterios de Aceptación:
- [ ] Catálogo de plantillas: "Familia", "Soltero", "Estudiante", "Jubilado"
- [ ] Cada plantilla incluye categorías y montos sugeridos
- [ ] Posibilidad de personalizar montos antes de aplicar
- [ ] Aplicación de plantilla crea múltiples presupuestos automáticamente
- [ ] Plantillas adaptadas a moneda del usuario
- [ ] Opción de guardar configuración actual como plantilla personal
- [ ] Compartir plantillas entre usuarios (futuro)
- [ ] Actualización periódica de plantillas estándar

**Estimación:** POR DEFINIR 
**Prioridad:** POR DEFINIR 

---

## Tareas Técnicas

### Backend/Database
- [ ] Crear tabla `budgets` con estructura completa
- [ ] Crear tabla `notifications` para gestionar alertas
- [ ] Implementar función de cálculo de progreso de presupuestos
- [ ] Crear Edge Function para verificación periódica de umbrales
- [ ] Implementar triggers para evaluación automática en nuevas transacciones
- [ ] Configurar políticas RLS para budgets y notifications
- [ ] Crear job scheduler para reset de presupuestos mensuales

### Frontend/UI
- [ ] Dashboard de presupuestos con barras de progreso
- [ ] Formulario de creación/edición de presupuestos
- [ ] Centro de notificaciones in-app
- [ ] Pantalla de histórico de cumplimiento
- [ ] Catálogo de plantillas de presupuestos
- [ ] Configuración de alertas por presupuesto
- [ ] Componentes de visualización de progreso

### Services/Logic
- [ ] BudgetService con métodos CRUD
- [ ] NotificationService para gestión de alertas
- [ ] ProgressCalculatorService para cálculos en tiempo real
- [ ] BudgetViewModel con Provider
- [ ] NotificationViewModel para centro de notificaciones
- [ ] Integración con FCM para push notifications

### Testing
- [ ] Tests unitarios para todos los services
- [ ] Tests de cálculo de progreso con diferentes escenarios
- [ ] Tests de generación de notificaciones
- [ ] Tests de performance para cálculos complejos
- [ ] Tests de integración con sistema de transacciones

---

## Riesgos y Mitigaciones

| Riesgo | Impacto | Probabilidad | Mitigación |
|--------|---------|--------------|------------|
| Spam de notificaciones | Alto | Media | Rate limiting y configuración granular |
| Cálculos incorrectos de progreso | Alto | Media | Tests exhaustivos y validación cruzada |
| Performance con muchos presupuestos | Medio | Media | Optimización de consultas y cache |
| Notificaciones push no llegan | Medio | Alta | Fallback a notificaciones in-app |
| Usuarios ignoran presupuestos | Alto | Alta | UX intuitiva y gamificación |

---

## Reglas de Negocio Específicas

### Cálculo de Progreso
- **Gastos considerados:** Solo transacciones de tipo "expense" en el período
- **Período activo:** Desde fecha de inicio hasta fecha de fin (o fin de período)
- **Moneda:** Conversión automática si transacciones en diferente moneda
- **Actualización:** En tiempo real con cada nueva transacción

### Generación de Alertas
- **Umbrales estándar:** 50%, 80%, 90%, 100% (configurables)
- **Frecuencia máxima:** 1 alerta por umbral por día
- **Prioridad:** In-app (siempre), Push (80%+), Email (100%+)
- **Contenido:** Categoría, monto gastado, restante, período

### Reset de Presupuestos
- **Mensual:** Día 1 de cada mes a las 00:00
- **Semanal:** Domingo a las 00:00
- **Anual:** 1 de enero a las 00:00
- **Automático:** Sin intervención del usuario

### Validaciones
- **Monto mínimo:** Mayor a 0 en moneda del presupuesto
- **Período válido:** Fecha inicio ≤ fecha fin
- **Categoría única:** Un presupuesto activo por categoría por período
- **Límite de presupuestos:** Máximo 20 presupuestos activos por usuario

---

## Integración con Otras Épicas

### Con Transacciones (E02)
- Cada transacción evalúa automáticamente presupuestos relacionados
- Cálculo de progreso se actualiza en tiempo real
- Transferencias no afectan presupuestos

### Con Categorías
- Presupuestos se asocian a categorías existentes
- Eliminación de categoría requiere reasignación de presupuestos

### Con Visualización (E05)
- Gráficos incluyen líneas de presupuesto como referencia
- Reportes muestran cumplimiento histórico

### Con Notificaciones
- Sistema unificado de notificaciones
- Configuración global de preferencias

---

## Métricas de Éxito

- **Adopción de presupuestos** > 70% de usuarios activos
- **Cumplimiento promedio** > 85% en presupuestos activos
- **Tiempo de configuración** < 2 minutos por presupuesto
- **Efectividad de alertas** > 60% llevan a revisión de gastos
- **Precisión de cálculos** 100% (sin discrepancias)

---

## Notas Adicionales

### Consideraciones de UX
- **Visualización clara** del progreso con colores intuitivos
- **Configuración simple** con valores predeterminados inteligentes
- **Notificaciones accionables** con enlaces directos
- **Feedback positivo** cuando se cumplen presupuestos

### Consideraciones Técnicas
- **Cache inteligente** para cálculos frecuentes
- **Optimización** de consultas agregadas
- **Batching** de notificaciones para reducir spam
- **Escalabilidad** para usuarios con muchos presupuestos

### Futuras Mejoras
- **Presupuestos inteligentes** con IA (recomendaciones automáticas)
- **Presupuestos colaborativos** para familias
- **Integración con metas** de ahorro
- **Gamificación** con logros y streaks de cumplimiento
- **Análisis predictivo** de tendencias de gasto