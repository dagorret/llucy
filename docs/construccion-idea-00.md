# Plan de construcción de Lucy

## 1) Comandos CLI atómicos

Crear comandos pequeños, donde cada uno haga **una sola tarea**.

Ejemplos:

```
teams:create-userteams:assign-licenseteams:delete-usermoodle:copy-coursemoodle:enroll-studentmoodle:unenroll-student
```

Cada comando debe:

```
recibir parámetros clarosejecutar una sola accióndevolver código de resultadoregistrar errorser testeable
```

Objetivo: probar clases, entidades y llamadas reales a APIs.

---

## 2) Modelo de importación de datos

Crear el modelo para traer datos externos:

```
UTILucyMoodleTeams
```

Primero con:

```
mockups de APIdatos simuladoscasos controlados
```

Objetivo: validar estructura antes de depender de APIs reales.

---

## 3) Tablas y conjuntos operativos

Mostrar en el sistema web:

```
preinscriptosaspirantesalumnoscambios de datoseventos detectadosacciones pendientes
```

Desde esas tablas, definir qué registros deben generar acciones.

Ejemplo:

```
aspirante nuevo→ crear usuario Teams→ asignar licencia→ copiar curso Moodle→ enrolar alumno→ enviar email
```

---

## 4) Procesamiento de colas

Convertir esas acciones en jobs:

```
pendingprocessingdonefailedretrycancelled
```

Cada job debe tener:

```
idempotenciareintentoslogserroresresultado externotimestamp
```

---

## 5) Panel web de administración

Mostrar qué pasó:

```
eventos generadoscomandos ejecutadoscolas pendienteserroresreintentoshistorial por personahistorial por cursohistorial por integración
```

Y permitir acciones manuales:

```
reintentarcancelarforzar ejecuciónmarcar como resueltover payloadver respuesta API
```

# Resumen arquitectónico

```
1. Comandos atómicos2. Importación de datos3. Detección de acciones4. Colas5. Panel de control
```
