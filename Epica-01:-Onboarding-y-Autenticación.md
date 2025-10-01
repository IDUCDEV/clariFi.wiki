# Épica 01: Onboarding y Autenticación

## Información General

**Identificador:** E01-ONBOARDING-AUTH  
**Prioridad:** POR DEFINIR
**Estimación:** POR DEFINIR
**Sprint:** POR DEFINIR
**Dependencias:** POR DEFINIR

## Descripción

Como **usuario nuevo de la aplicación PFM**, quiero poder **registrarme, autenticarme y configurar mi perfil inicial** de manera intuitiva y segura, para **comenzar a gestionar mis finanzas personales con la aplicación**.

Esta épica abarca todo el proceso de incorporación del usuario, desde el primer contacto con la app hasta tener una cuenta funcional lista para usar.

---
## Definition of Ready (DoR)

### Criterios de Aceptación de la Épica
- [ ] **Mockups y wireframes** de todas las pantallas de onboarding aprobados por UX/UI
- [ ] **Esquema de base de datos** de usuarios definido y revisado
- [ ] **Integración con Supabase Auth** documentada y configurada en entorno de desarrollo
- [ ] **Flujo de navegación** entre pantallas definido y documentado
- [ ] **Requisitos de seguridad** (encriptación, validaciones) especificados
- [ ] **Criterios de validación** de email y contraseña definidos
- [ ] **Manejo de errores** documentado para todos los escenarios posibles

### Criterios Técnicos
- [ ] Configuración de **Supabase** completada en proyecto
- [ ] **Schemas de validación** de formularios definidos
- [ ] **Estructura de routing** con go_router implementada
- [ ] **ViewModels y Services** base creados
- [ ] **Tests unitarios** planificados para servicios de autenticación

### Criterios de Negocio
- [ ] **Políticas de privacidad** y términos legales aprobados
- [ ] **Monedas soportadas** definidas (mínimo VES, USD)
- [ ] **Configuraciones regionales** especificadas
- [ ] **Flujo de recuperación** de contraseña definido

---

## Definition of Done (DoD)

### Funcionalidad Completada
- [ ] **Registro de usuario** con email/contraseña funcional
- [ ] **Login de usuario** con validación y manejo de errores
- [ ] **Configuración de perfil inicial** (nombre, moneda preferida, región)
- [ ] **Navegación automática** a dashboard después del onboarding
- [ ] **Validaciones client-side** de formularios implementadas
- [ ] **Manejo de estados de carga** y errores en todas las pantallas
- [ ] **Logout funcional** con limpieza de sesión

### Calidad y Testing
- [ ] **Tests unitarios** escritos y pasando (cobertura >80%)
- [ ] **Tests de integración** con Supabase funcionando
- [ ] **Tests de UI** automatizados para flujos críticos
- [ ] **Validación manual** en dispositivos iOS y Android
- [ ] **Manejo de casos edge** (sin internet, errores del server, etc.)

### Seguridad
- [ ] **Encriptación de contraseñas** implementada
- [ ] **Validación de tokens** JWT funcional
- [ ] **Sesión persistente** segura implementada
- [ ] **Rate limiting** básico en formularios
- [ ] **Sanitización de inputs** implementada

### Documentación y Entrega
- [ ] **Código revisado** por al menos 2 desarrolladores
- [ ] **Documentación técnica** actualizada
- [ ] **Casos de prueba** documentados
- [ ] **Deploy en entorno staging** exitoso
- [ ] **Demo funcional** lista para stakeholders

---

## Historias de Usuario

### HU-01.1: Registro de Usuario
**Como** usuario nuevo  
**Quiero** crear una cuenta con email y contraseña  
**Para** acceder a la aplicación de finanzas personales  

#### Criterios de Aceptación:
- [ ] Formulario de registro con campos: email, contraseña, confirmar contraseña
- [ ] Validación de email formato válido
- [ ] Validación de contraseña (mín. 8 caracteres, 1 mayúscula, 1 número)
- [ ] Confirmación de contraseña debe coincidir
- [ ] Mensaje de error claro si email ya existe
- [ ] Confirmación por email opcional (nice-to-have)
- [ ] Redirección automática a configuración de perfil tras registro exitoso

**Estimación:** POR DEFINIR
**Prioridad:** POR DEFINIR

---

### HU-01.2: Login de Usuario
**Como** usuario registrado  
**Quiero** iniciar sesión con mis credenciales  
**Para** acceder a mis datos financieros  

#### Criterios de Aceptación:
- [ ] Formulario de login con email y contraseña
- [ ] Validación de credenciales contra Supabase
- [ ] Mensaje de error específico para credenciales incorrectas
- [ ] Opción "Recordar sesión" con checkbox
- [ ] Link a recuperación de contraseña
- [ ] Redirección a dashboard principal tras login exitoso
- [ ] Manejo de sesión expirada

**Estimación:** POR DEFINIR
**Prioridad:** POR DEFINIR

---

### HU-01.3: Configuración de Perfil Inicial
**Como** usuario nuevo  
**Quiero** configurar mi perfil básico (nombre, moneda, región)  
**Para** personalizar la aplicación según mis necesidades  

#### Criterios de Aceptación:
- [ ] Formulario con campos: nombre completo, nombre de usuario, moneda preferida, región
- [ ] Lista desplegable con monedas soportadas (VES, USD, EUR, etc.)
- [ ] Lista desplegable con regiones/idiomas
- [ ] Validación de nombre obligatorio
- [ ] Botón "Continuar" que guarde configuración
- [ ] Posibilidad de saltar configuración (valores por defecto)
- [ ] Redirección a tutorial o dashboard

**Estimación:** POR DEFINIR
**Prioridad:** POR DEFINIR

---

### HU-01.4: Recuperación de Contraseña
**Como** usuario registrado  
**Quiero** recuperar mi contraseña si la olvido  
**Para** poder volver a acceder a mi cuenta  

#### Criterios de Aceptación:
- [ ] Link "¿Olvidaste tu contraseña?" en pantalla de login
- [ ] Formulario para ingresar email de recuperación
- [ ] Envío de email con link de reset
- [ ] Formulario de nueva contraseña con validaciones
- [ ] Confirmación de cambio exitoso
- [ ] Redirección automática a login tras cambio

**Estimación:** POR DEFINIR
**Prioridad:** POR DEFINIR

---

## Tareas Técnicas

### Backend/Database
- [ ] Configurar tabla `users` en Supabase
- [ ] Configurar políticas RLS para usuarios
- [ ] Configurar Supabase Auth con providers email/password
- [ ] Implementar triggers para creación de perfil automático

### Frontend/UI
- [ ] Crear pantallas: splash, login, registro, configuración perfil
- [ ] Implementar validadores de formularios
- [ ] Crear componentes reutilizables (InputField, Button, etc.)
- [ ] Implementar manejo global de errores

### Services/Logic
- [ ] Crear AuthService con métodos login/register/logout
- [ ] Crear UserService para gestión de perfiles
- [ ] Implementar AuthViewModel con Provider
- [ ] Configurar go_router con guards de autenticación

### Testing
- [ ] Tests unitarios para AuthService
- [ ] Tests unitarios para validadores
- [ ] Tests de integración con Supabase
- [ ] Tests de UI para flujos principales

---

## Riesgos y Mitigaciones

| Riesgo | Impacto | Probabilidad | Mitigación |
|--------|---------|--------------|------------|
| Problemas con Supabase Auth | Alto | Baja | Tener plan B con Firebase Auth |
| Validaciones complejas de contraseña | Medio | Media | Usar librerías probadas de validación |
| UX confusa en onboarding | Alto | Media | Testing temprano con usuarios |
| Problemas de conectividad | Medio | Alta | Implementar manejo offline básico |

---

## Notas Adicionales

### Consideraciones de UX
- El onboarding debe ser **rápido** (máximo 3 pasos)
- **Skipear configuración** opcional debe estar visible
- **Feedback visual** claro en todos los estados de carga
- **Mensajes de error** amigables y accionables

### Consideraciones Técnicas
- Usar **Supabase Auth** como proveedor principal
- Implementar **sesión persistente** con tokens seguros
- **Validaciones tanto client-side como server-side**
- Preparar estructura para **login social** futuro (Google, Apple)

### Métricas de Éxito
- **Tiempo promedio** de onboarding < 2 minutos
- **Tasa de abandono** en registro < 30%
- **Tasa de éxito** en primer login > 95%
- **Cero errores críticos** en flujo de autenticación