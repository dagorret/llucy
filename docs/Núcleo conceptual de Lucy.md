## Núcleo conceptual de Lucy

Yo pensaría Lucy así:

```
Lucy no “crea usuarios” directamente.Lucy registra acciones y las procesa.
```

Ejemplo:

```
Alumno detectado→ crear acción: crear Teams→ crear acción: enrolar Moodle→ crear acción: enviar correo→ worker procesa→ registra resultado→ admin ve estado
```

## Módulos principales

```
1. Alumnos2. Usuarios internos3. Roles y permisos4. Acciones5. Colas / jobs6. Integraciones   - UTI API   - Moodle API   - Microsoft Teams / Graph API7. Correos8. Reportes9. Auditoría10. Configuración
```

## Roles

```
Administrador├─ configura sistema├─ gestiona roles├─ ve todo├─ reintenta acciones└─ genera reportesEmpleado / Soporte├─ consulta alumnos├─ procesa acciones permitidas├─ resetea clave Teams├─ verifica Moodle└─ envía correos según permisoComún├─ acceso limitado└─ consulta/operación básica
```

## Modelo clave: acciones

Tabla central:

```
actions├─ id├─ student_id├─ type│  ├─ consult_uti│  ├─ create_teams_user│  ├─ reset_teams_password│  ├─ enroll_moodle│  ├─ verify_moodle_access│  ├─ send_email│  ├─ create_moodle_course│  └─ sync_course_teachers├─ status│  ├─ pending│  ├─ processing│  ├─ success│  ├─ failed│  └─ cancelled├─ payload├─ result├─ error_message├─ attempts├─ created_by├─ processed_at└─ created_at
```

Esto te da trazabilidad total.

## Flujo función 1

```
Consulta API UTI↓Lucy valida respuesta↓si no existe:  - crea usuario Teams  - enrola en Moodle  - envía correo↓registra cada paso↓admin ve informe de cola
```

No lo haría como una única operación gigante. Lo haría como varias acciones encadenadas.

## Flujo función 2

```
Admin crea alumnos externos↓puede disparar acciones manuales:  - enrolar  - crear Teams  - enviar correo  - verificar Moodle↓puede enviar mails masivos↓puede generar listados/reportes
```

## Stack recomendado

```
Laravel APIVueJS frontendPostgreSQLRedisLaravel QueuesLaravel SchedulerNginxPodmanMailpit en dev
```

Opcional muy útil:

```
Laravel Horizon
```

Para ver colas, jobs fallidos, tiempos, reintentos.

## Decisión

Para Lucy:

```
Backend: Laravel / PHP 8.4Frontend: VueJSDB: PostgreSQLQueue: RedisDeploy: PodmanProxy: Nginx
```

Python lo dejaría solo si más adelante aparece un proceso muy específico donde convenga un microservicio. Pero **el sistema principal lo haría en Laravel**
