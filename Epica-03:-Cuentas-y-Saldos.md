# Épica 03: Cuentas y Saldos

## Información General

**Identificador:** E03-CUENTAS-SALDOS  
**Prioridad:** POR DEFINIR
**Estimación:** POR DEFINIR
**Sprint:** POR DEFINIR
**Dependencias:** E01-ONBOARDING-AUTH  

## Descripción

Como **usuario de la aplicación PFM**, quiero poder **crear y gestionar múltiples cuentas financieras** (efectivo, bancos, tarjetas, billeteras digitales), **visualizar saldos individuales y consolidados**, y **establecer una cuenta por defecto**, para **organizar mis finanzas según mis diferentes medios de pago y obtener una visión integral de mi patrimonio**.

Esta épica permite al usuario estructurar sus finanzas en múltiples cuentas, siendo fundamental para el funcionamiento del resto de la aplicación.

---

## Definition of Ready (DoR)

### Criterios de Aceptación de la Épica
- [ ] **Esquema de base de datos** para accounts completado y revisado
- [ ] **Tipos de cuenta** definidos (cash, bank, card, wallet, other)
- [ ] **Wireframes y mockups** de pantallas de cuentas aprobados
- [ ] **Lógica de consolidación** de saldos documentada
- [ ] **Manejo de múltiples monedas** por cuenta especificado
- [ ] **Reglas de cuenta por defecto** definidas
- [ ] **Validaciones de saldo** (negativos, límites) documentadas

### Criterios Técnicos
- [ ] **Modelo Account** con todos los atributos definido
- [ ] **APIs de Supabase** para CRUD de cuentas planificadas
- [ ] **ViewModels y Services** para cuentas diseñados
- [ ] **Integración con transacciones** para actualización de saldos
- [ ] **Cálculos de consolidación** con conversión de monedas

### Criterios de Negocio
- [ ] **Límite de cuentas** por usuario definido (si aplica)
- [ ] **Monedas soportadas** listadas y validadas
- [ ] **Tipos de cuenta** aprobados por stakeholders
- [ ] **Reglas de eliminación** de cuentas con transacciones

---

## Definition of Done (DoD)

### Funcionalidad Completada
- [ ] **CRUD completo** de cuentas (Create, Read, Update, Delete)
- [ ] **Visualización de saldos** individuales y consolidado
- [ ] **Gestión de cuenta por defecto** funcional
- [ ] **Soporte para múltiples monedas** por cuenta
- [ ] **Validaciones de eliminación** (cuentas con saldo no cero)
- [ ] **Actualización automática** de saldos con transacciones
- [ ] **Dashboard de resumen** de todas las cuentas

### Calidad y Testing
- [ ] **Tests unitarios** escritos y pasando (cobertura >80%)
- [ ] **Tests de integración** con transacciones
- [ ] **Tests de UI** para todos los flujos
- [ ] **Tests de validación** para casos edge
- [ ] **Tests de performance** para múltiples cuentas

### Seguridad y Validación
- [ ] **Autorización de usuario** para todas las operaciones
- [ ] **Validación de datos** (nombres, tipos, monedas)
- [ ] **Prevención de eliminación** accidental de cuentas con datos
- [ ] **Auditoría de cambios** en cuentas importantes

### Documentación y Entrega
- [ ] **Documentación técnica** actualizada
- [ ] **Manual de usuario** para gestión de cuentas
- [ ] **Código revisado** por equipo
- [ ] **Deploy en staging** exitoso

---

## Historias de Usuario

### HU-03.1: Crear Nueva Cuenta
**Como** usuario  
**Quiero** crear una nueva cuenta financiera (banco, efectivo, tarjeta, etc.)  
**Para** organizar mis transacciones según el medio de pago utilizado  

#### Criterios de Aceptación:
- [ ] Formulario con campos: nombre, tipo, moneda, saldo inicial (opcional)
- [ ] Lista desplegable de tipos: Efectivo, Banco, Tarjeta, Billetera Digital, Otro
- [ ] Lista desplegable de monedas soportadas
- [ ] Validación de nombre obligatorio y único para el usuario
- [ ] Saldo inicial por defecto en 0, pero puede modificarse
- [ ] Opción de marcar como "cuenta por defecto"
- [ ] Confirmación visual de cuenta creada
- [ ] Redirección a lista de cuentas tras creación

**Estimación:** POR DEFINIR
**Prioridad:** POR DEFINIR

---

### HU-03.2: Visualizar Lista de Cuentas
**Como** usuario  
**Quiero** ver todas mis cuentas con sus saldos actuales  
**Para** tener una visión general de mis finanzas  

#### Criterios de Aceptación:
- [ ] Lista de todas las cuentas del usuario
- [ ] Cada cuenta muestra: nombre, tipo (con icono), saldo, moneda
- [ ] Indicador visual de cuenta por defecto (estrella, badge)
- [ ] Saldo total consolidado en la parte superior
- [ ] Conversión automática a moneda principal para consolidación
- [ ] Pull-to-refresh para actualizar saldos
- [ ] Tap en cuenta abre detalles/edición
- [ ] Botón flotante para agregar nueva cuenta

**Estimación:** POR DEFINIR 
**Prioridad:** POR DEFINIR

---

### HU-03.3: Editar Cuenta Existente
**Como** usuario  
**Quiero** modificar los datos de una cuenta existente  
**Para** mantener la información actualizada  

#### Criterios de Aceptación:
- [ ] Formulario pre-llenado con datos actuales
- [ ] Permitir cambiar: nombre, tipo, moneda
- [ ] NO permitir cambiar saldo directamente (solo via transacciones)
- [ ] Validaciones iguales que en creación
- [ ] Opción de marcar/desmarcar como cuenta por defecto
- [ ] Confirmación antes de guardar cambios
- [ ] Actualización automática en lista tras edición
- [ ] Manejo de errores y validaciones

**Estimación:** POR DEFINIR 
**Prioridad:** POR DEFINIR

---

### HU-03.4: Eliminar Cuenta
**Como** usuario  
**Quiero** eliminar una cuenta que ya no uso  
**Para** mantener mi lista de cuentas organizada  

#### Criterios de Aceptación:
- [ ] Botón eliminar en vista de detalle de cuenta
- [ ] Confirmación obligatoria antes de eliminar
- [ ] Validación: no eliminar si tiene saldo diferente a cero
- [ ] Validación: no eliminar si tiene transacciones asociadas
- [ ] Opción de transferir saldo a otra cuenta antes de eliminar
- [ ] Si es cuenta por defecto, promover otra cuenta automáticamente
- [ ] Soft delete para mantener integridad histórica (opcional)
- [ ] Mensaje explicativo si no se puede eliminar

**Estimación:** POR DEFINIR  
**Prioridad:** POR DEFINIR

---

### HU-03.5: Establecer Cuenta por Defecto
**Como** usuario  
**Quiero** designar una cuenta como predeterminada  
**Para** que se seleccione automáticamente al crear transacciones  

#### Criterios de Aceptación:
- [ ] Solo una cuenta puede ser "por defecto" a la vez
- [ ] Indicador visual claro en lista de cuentas
- [ ] Cambiar cuenta por defecto desmarca la anterior automáticamente
- [ ] Nueva cuenta puede marcarse como por defecto al crearla
- [ ] Formulario de transacciones pre-selecciona cuenta por defecto
- [ ] Si se elimina cuenta por defecto, promover otra automáticamente
- [ ] Persistencia de configuración por usuario

**Estimación:** POR DEFINIR
**Prioridad:** POR DEFINIR

---

### HU-03.6: Ver Resumen Consolidado de Patrimonio
**Como** usuario  
**Quiero** ver el valor total de todas mis cuentas en una sola moneda  
**Para** conocer mi patrimonio total  

#### Criterios de Aceptación:
- [ ] Dashboard con patrimonio total en moneda principal del usuario
- [ ] Desglose por tipo de cuenta (efectivo, bancos, tarjetas, etc.)
- [ ] Conversión automática de diferentes monedas
- [ ] Gráfico de distribución por tipo de cuenta (opcional)
- [ ] Actualización en tiempo real al cambiar saldos
- [ ] Indicador de última actualización
- [ ] Opción de cambiar moneda de visualización temporalmente

**Estimación:** POR DEFINIR  
**Prioridad:** POR DEFINIR

---

## Tareas Técnicas

### Backend/Database
- [ ] Crear tabla `accounts` con estructura completa
- [ ] Implementar triggers para validación de cuenta por defecto única
- [ ] Crear función de consolidación de saldos
- [ ] Configurar políticas RLS para cuentas
- [ ] Implementar soft delete si se requiere
- [ ] Crear índices para consultas optimizadas

### Frontend/UI
- [ ] Pantalla de lista de cuentas con resumen
- [ ] Formulario de nueva cuenta con validaciones
- [ ] Pantalla de detalle/edición de cuenta
- [ ] Dashboard de patrimonio consolidado
- [ ] Componente selector de tipo de cuenta
- [ ] Modal de confirmación para eliminaciones
- [ ] Indicadores visuales para cuenta por defecto

### Services/Logic
- [ ] AccountService con métodos CRUD
- [ ] BalanceService para cálculos consolidados
- [ ] CurrencyService para conversiones
- [ ] AccountViewModel con Provider
- [ ] Validadores para formularios de cuentas

### Testing
- [ ] Tests unitarios para AccountService
- [ ] Tests de validación de reglas de negocio
- [ ] Tests de consolidación de saldos
- [ ] Tests de UI para todos los flujos
- [ ] Tests de integración con transacciones

---

## Riesgos y Mitigaciones

| Riesgo | Impacto | Probabilidad | Mitigación |
|--------|---------|--------------|------------|
| Inconsistencia en saldos consolidados | Alto | Media | Validaciones y recálculo automático |
| Problemas de conversión de monedas | Medio | Alta | APIs confiables y cache de tasas |
| Eliminación accidental de cuentas | Alto | Baja | Confirmaciones múltiples y soft delete |
| Performance con muchas cuentas | Medio | Baja | Optimización de consultas y cache |

---

## Reglas de Negocio Específicas

### Cuenta por Defecto
- **Solo una** cuenta puede ser por defecto por usuario
- **Automática:** Si usuario no tiene cuenta por defecto, la primera creada se marca automáticamente
- **Eliminación:** Si se elimina cuenta por defecto, se asigna a la más antigua restante

### Saldos y Actualización
- **Saldo inicial** se establece solo al crear la cuenta
- **Actualizaciones** posteriores solo via transacciones
- **Consolidación** se calcula en tiempo real sumando todas las cuentas
- **Conversión** usa tasa del día para monedas diferentes

### Eliminación de Cuentas
- **Prohibido** eliminar si saldo ≠ 0
- **Prohibido** eliminar si tiene transacciones asociadas
- **Opción:** Transferir saldo antes de eliminar
- **Soft delete** mantiene integridad histórica

### Validaciones
- **Nombre único** por usuario (case-insensitive)
- **Tipos permitidos:** cash, bank, card, wallet, other
- **Monedas válidas** según configuración global
- **Límite máximo** de cuentas por usuario (configurable)

---

## Integración con Otras Épicas

### Con Transacciones (E02)
- Cada transacción debe asociarse a una cuenta válida
- Saldos se actualizan automáticamente con cada transacción
- Transferencias involucran dos cuentas

### Con Presupuestos (E04)
- Presupuestos pueden filtrarse por cuenta específica
- Alertas consideran saldos por cuenta

### Con Visualización (E05)
- Gráficos pueden segmentarse por cuenta
- Reportes incluyen análisis por tipo de cuenta

---

## Métricas de Éxito

- **Promedio de cuentas** por usuario activo: 2-4 cuentas
- **Tiempo de creación** de cuenta < 1 minuto
- **Precisión de consolidación** 100% (sin discrepancias)
- **Adopción de múltiples cuentas** > 60% de usuarios
- **Errores en cálculo de saldos** < 0.01%

---

## Notas Adicionales

### Consideraciones de UX
- **Iconografía clara** para diferentes tipos de cuenta
- **Colores diferenciados** para mejor identificación visual
- **Shortcuts** para acciones frecuentes
- **Estados vacíos** informativos para nuevos usuarios

### Consideraciones Técnicas
- **Cache inteligente** para saldos consolidados
- **Optimización** de consultas para múltiples cuentas
- **Preparación** para futura integración con bancos
- **Escalabilidad** para usuarios con muchas cuentas

### Futuras Mejoras
- **Conexión con APIs bancarias** para sincronización automática
- **Categorización automática** por tipo de cuenta
- **Alertas de saldo bajo** por cuenta
- **Análisis de uso** por cuenta más/menos utilizada