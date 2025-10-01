# Épica 06: Exportes y Gestión de Archivos

## Información General

**Identificador:** E06-EXPORTES-ARCHIVOS  
**Prioridad:** POR DEFINIR
**Estimación:** POR DEFINIR
**Sprint:** POR DEFINIR
**Dependencias:** E02-TRANSACCIONES, E05-VISUALIZACION-REPORTES  

## Descripción

Como **usuario de la aplicación PFM**, quiero poder **exportar mis datos financieros en formatos CSV y PDF**, **generar reportes personalizados con gráficas**, y **gestionar mis archivos exportados**, para **compartir información con asesores financieros, realizar análisis externos, cumplir requisitos contables o mantener respaldos de mis datos**.

Esta épica permite al usuario extraer y utilizar sus datos financieros fuera de la aplicación de manera organizada y profesional.

---

## Definition of Ready (DoR)

### Criterios de Aceptación de la Épica
- [ ] **Formatos de exportación** definidos (CSV, PDF, Excel opcional)
- [ ] **Contenido de exportes** especificado por tipo
- [ ] **Plantillas de PDF** diseñadas y aprobadas
- [ ] **Filtros de exportación** documentados
- [ ] **Límites de datos** por export definidos
- [ ] **Configuración de storage** en Supabase completada
- [ ] **Políticas de retención** de archivos especificadas

### Criterios Técnicos
- [ ] **Supabase Storage** configurado para archivos de usuario
- [ ] **Edge Functions** para generación de PDFs planificadas
- [ ] **Librerías de generación** de archivos seleccionadas
- [ ] **Estructura de metadatos** de exports definida
- [ ] **APIs de descarga** diseñadas

### Criterios de Negocio
- [ ] **Límites de tamaño** de archivos establecidos
- [ ] **Frecuencia máxima** de exports por usuario definida
- [ ] **Tiempo de retención** de archivos especificado
- [ ] **Formatos profesionales** para uso contable aprobados

---

## Definition of Done (DoD)

### Funcionalidad Completada
- [ ] **Exportación CSV** de transacciones con filtros
- [ ] **Generación de reportes PDF** con gráficas
- [ ] **Gestión de archivos** exportados (lista, descarga, eliminación)
- [ ] **Filtros avanzados** para seleccionar datos a exportar
- [ ] **Previsualizaciones** antes de generar export
- [ ] **Notificaciones** cuando export esté listo
- [ ] **Compartir archivos** via email o links temporales
- [ ] **Historial de exports** realizados

### Calidad y Testing
- [ ] **Tests unitarios** para generación de archivos (cobertura >80%)
- [ ] **Tests de integración** con Supabase Storage
- [ ] **Tests de performance** para exports grandes
- [ ] **Tests de formatos** y validación de archivos generados
- [ ] **Tests de seguridad** para acceso a archivos

### Seguridad y Validación
- [ ] **Autorización** para acceso a archivos propios únicamente
- [ ] **Links temporales** con expiración para compartir
- [ ] **Validación de tamaño** de datos a exportar
- [ ] **Rate limiting** en generación de exports
- [ ] **Limpieza automática** de archivos expirados

### Documentación y Entrega
- [ ] **Manual de uso** de exports
- [ ] **Documentación técnica** de APIs
- [ ] **Ejemplos de archivos** generados
- [ ] **Deploy en staging** exitoso

---

## Historias de Usuario

### HU-06.1: Exportar Transacciones a CSV
**Como** usuario  
**Quiero** exportar mis transacciones a un archivo CSV con filtros personalizados  
**Para** analizarlas en Excel o compartirlas con mi contador  

#### Criterios de Aceptación:
- [ ] Panel de filtros: rango de fechas, categorías, cuentas, tipos de transacción
- [ ] Previsualización de datos a exportar (primeras 10 filas)
- [ ] Selección de columnas a incluir en el export
- [ ] Formato CSV estándar con headers en español/inglés
- [ ] Encoding UTF-8 para caracteres especiales
- [ ] Límite máximo de 10,000 transacciones por export
- [ ] Generación asíncrona con notificación cuando esté listo
- [ ] Descarga directa o envío por email

**Estimación:** POR DEFINIR  
**Prioridad:** POR DEFINIR

---

### HU-06.2: Generar Reporte PDF con Gráficas
**Como** usuario  
**Quiero** generar un reporte PDF profesional con mis gráficas y resúmenes financieros  
**Para** presentarlo a mi asesor financiero o banco  

#### Criterios de Aceptación:
- [ ] Plantilla profesional con logo/branding de la app
- [ ] Portada con información del usuario y período del reporte
- [ ] Resumen ejecutivo con KPIs principales
- [ ] Gráficas embebidas (gastos por categoría, tendencias, presupuestos)
- [ ] Tablas detalladas de transacciones principales
- [ ] Análisis automático con insights relevantes
- [ ] Filtros para personalizar contenido del reporte
- [ ] Generación optimizada para impresión A4

**Estimación:** POR DEFINIR  
**Prioridad:** POR DEFINIR

---

### HU-06.3: Gestionar Archivos Exportados
**Como** usuario  
**Quiero** ver una lista de todos mis exports generados con opción de descargar o eliminar  
**Para** organizar mis archivos y evitar acumulación innecesaria  

#### Criterios de Aceptación:
- [ ] Lista de exports con: nombre, tipo, fecha de creación, tamaño, estado
- [ ] Estados: generando, listo, expirado, error
- [ ] Filtros por: tipo de archivo, fecha, estado
- [ ] Acción de descarga para archivos listos
- [ ] Acción de eliminación con confirmación
- [ ] Indicador de tiempo restante antes de expiración
- [ ] Re-generación de exports expirados
- [ ] Límite de almacenamiento por usuario visible

**Estimación:** POR DEFINIR  
**Prioridad:** POR DEFINIR

---

### HU-06.4: Compartir Exports por Email
**Como** usuario  
**Quiero** enviar mis exports directamente por email a destinatarios específicos  
**Para** compartir información financiera de forma segura  

#### Criterios de Aceptación:
- [ ] Campo para ingresar email(s) de destinatarios
- [ ] Mensaje personalizable en el email
- [ ] Adjuntar archivo o enviar link temporal seguro
- [ ] Links con expiración configurable (24h, 7 días, 30 días)
- [ ] Confirmación de envío exitoso
- [ ] Log de compartidos para auditoría
- [ ] Opción de proteger con contraseña
- [ ] Límite de 5 destinatarios por envío

**Estimación:** POR DEFINIR
**Prioridad:** POR DEFINIR

---

### HU-06.5: Programar Exports Automáticos
**Como** usuario  
**Quiero** programar exports automáticos mensuales de mis transacciones  
**Para** recibir reportes regulares sin tener que generarlos manualmente  

#### Criterios de Aceptación:
- [ ] Configuración de frecuencia: mensual, trimestral, anual
- [ ] Selección de formato: CSV, PDF, o ambos
- [ ] Configuración de filtros para export automático
- [ ] Envío automático por email a direcciones configuradas
- [ ] Notificación cuando export automático se genere
- [ ] Historial de exports automáticos realizados
- [ ] Opción de pausar/reanudar programación
- [ ] Límite de 3 programaciones activas por usuario

**Estimación:** POR DEFINIR
**Prioridad:** POR DEFINIR

---

## Tareas Técnicas

### Backend/Database
- [ ] Configurar Supabase Storage con buckets para exports
- [ ] Crear tabla `exports` para metadatos de archivos
- [ ] Implementar Edge Function para generación de CSV
- [ ] Implementar Edge Function para generación de PDF
- [ ] Crear job scheduler para exports automáticos
- [ ] Configurar políticas RLS para Storage
- [ ] Implementar limpieza automática de archivos expirados

### Frontend/UI
- [ ] Pantalla de configuración de exports con filtros
- [ ] Lista de archivos exportados con acciones
- [ ] Progress indicator para generación asíncrona
- [ ] Preview de contenido antes de exportar
- [ ] Modal de compartir por email
- [ ] Configuración de exports automáticos
- [ ] Notificaciones para estados de export

### Services/Logic
- [ ] ExportService para generación de archivos
- [ ] CSVGeneratorService para formato CSV
- [ ] PDFGeneratorService para reportes PDF
- [ ] FileManagerService para gestión de archivos
- [ ] EmailService para compartir exports
- [ ] ExportViewModel con Provider

### Testing
- [ ] Tests unitarios para generadores de archivos
- [ ] Tests de integración con Storage
- [ ] Tests de performance para exports grandes
- [ ] Tests de formatos de archivos generados
- [ ] Tests de seguridad para acceso a archivos

---

## Especificaciones Técnicas

### Formato CSV
```csv
Fecha,Tipo,Categoria,Cuenta,Monto,Moneda,Nota
2024-01-15,Gasto,Alimentación,Efectivo,25.50,VES,Almuerzo restaurante
2024-01-15,Ingreso,Salario,Banco,1500.00,USD,Salario enero
```

### Estructura de Reporte PDF
1. **Portada**
   - Logo de la app
   - Nombre del usuario
   - Período del reporte
   - Fecha de generación

2. **Resumen Ejecutivo**
   - Balance total del período
   - Total ingresos vs gastos
   - Categoría con mayor gasto
   - Comparación con período anterior

3. **Gráficas**
   - Gastos por categoría (circular)
   - Tendencia mensual (líneas)
   - Distribución por cuenta (barras)

4. **Tablas Detalladas**
   - Top 20 transacciones por monto
   - Resumen por categoría
   - Resumen por cuenta

5. **Análisis y Recomendaciones**
   - Insights automáticos
   - Recomendaciones de optimización

### Metadatos de Exports
```sql
CREATE TABLE exports (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES users(id) ON DELETE CASCADE,
  type text CHECK(type IN ('csv','pdf')),
  file_path text, -- ruta en Supabase Storage
  file_size integer,
  status text CHECK(status IN ('generating','ready','expired','error')),
  params jsonb, -- filtros aplicados
  expires_at timestamptz,
  created_at timestamptz DEFAULT now()
);
```

---

## Riesgos y Mitigaciones

| Riesgo | Impacto | Probabilidad | Mitigación |
|--------|---------|--------------|------------|
| Archivos muy grandes consumen storage | Alto | Media | Límites de tamaño y limpieza automática |
| Generación de PDF lenta | Medio | Alta | Generación asíncrona y cache |
| Problemas de encoding en CSV | Medio | Media | UTF-8 y testing exhaustivo |
| Acceso no autorizado a archivos | Alto | Baja | RLS y links temporales seguros |
| Spam de exports por usuario | Medio | Media | Rate limiting y límites por usuario |

---

## Reglas de Negocio Específicas

### Límites y Restricciones
- **CSV máximo:** 10,000 transacciones por export
- **PDF máximo:** 2,000 transacciones por reporte
- **Tamaño máximo:** 50MB por archivo
- **Frecuencia:** Máximo 10 exports por día por usuario
- **Retención:** Archivos se eliminan automáticamente después de 30 días
- **Storage por usuario:** Máximo 500MB

### Formatos y Estándares
- **CSV:** UTF-8, separador coma, headers en primera fila
- **PDF:** A4, fuentes estándar, optimizado para impresión
- **Fechas:** Formato ISO (YYYY-MM-DD)
- **Montos:** 2 decimales, punto como separador decimal

### Seguridad
- **Autorización:** Solo archivos del usuario autenticado
- **Links temporales:** Expiración configurable
- **Rate limiting:** Máximo 1 export cada 30 segundos
- **Limpieza:** Archivos eliminados definitivamente tras expiración

---

## Integración con Otras Épicas

### Con Transacciones (E02)
- Datos base para todos los exports
- Filtros basados en campos de transacciones
- Incluye transacciones recurrentes

### Con Visualización (E05)
- Gráficas embebidas en reportes PDF
- Mismos cálculos estadísticos
- Consistencia visual con dashboard

### Con Cuentas (E03)
- Filtros por cuenta en exports
- Información de cuentas en reportes
- Consolidación de múltiples cuentas

### Con Presupuestos (E04)
- Análisis de cumplimiento en reportes
- Comparación presupuesto vs real
- Alertas incluidas en PDFs

---

## Métricas de Éxito

- **Adopción de exports** > 40% de usuarios activos usan exports
- **Formato preferido** CSV vs PDF según uso
- **Tiempo de generación** < 30 segundos para exports promedio
- **Tasa de errores** < 1% en generación de archivos
- **Satisfacción** > 4/5 en usabilidad de exports

---

## Notas Adicionales

### Consideraciones de UX
- **Progress indicators** claros durante generación
- **Previsualización** antes de confirmar export
- **Notificaciones** útiles sobre estado de archivos
- **Organización** intuitiva de archivos guardados

### Consideraciones Técnicas
- **Generación asíncrona** para no bloquear UI
- **Compression** para optimizar tamaño de archivos
- **Streaming** para archivos grandes
- **Error handling** robusto con reintentos

### Futuras Mejoras
- **Exports a Excel** con múltiples hojas
- **Sincronización** con Google Drive/Dropbox
- **Templates personalizables** para PDFs
- **Exports incrementales** (solo cambios desde último export)
- **API pública** para integraciones externas
- **Exports en tiempo real** via webhooks