# Python para el motor Lucy

Pero no “Python suelto”. Lo haría así:

```
Backend/API: FastAPI o DjangoWorkers: CeleryBroker: RedisDB: PostgreSQLFrontend: VueJSProxy: NginxDeploy: Podman
```

## Por qué ahora Python gana

Tu núcleo real es:

```
consultar fuentes externas periódicamentegenerar accionescrear tareas jerárquicasprocesar con límitesreintentarauditarrespetar rate limitsencadenar tareas padre/hijo
```

Eso se parece más a un **motor de procesos** que a una app CRUD.

Laravel también puede hacerlo, pero Celery en Python es muy natural para esto.

## Modelo conceptual

No pensaría solo en “jobs”. Pensaría en:

```
Proceso └─ Acción padre     └─ Acción hija         └─ Acción nieta
```

Ejemplo:

```
Aspirante detectado└─ Crear cuenta Teams   └─ Enrolar en Moodle      └─ Enviar correo
```

Cada tarea tendría:

```
status:- pending- blocked- running- success- failed- retrying- cancelled
```

Y dependencias:

```
parent_task_iddepends_on_task_id
```

## Tablas centrales

```
studentsexternal_sourcessync_runsactionsaction_taskstask_attemptsmail_queuecoursesenrollmentsintegration_logs
```

La más importante:

```
action_tasks├─ id├─ action_id├─ parent_id├─ student_id├─ type├─ status├─ priority├─ payload├─ result├─ error├─ attempts├─ max_attempts├─ run_after├─ started_at├─ finished_at└─ created_at
```

## Scheduler

Tendría procesos programados:

```
Cada X horas:- sync_prescriptos- sync_aspirantes- sync_alumnosCada X horas:- sync_materias_cuatrimestre- generar enrolamientos Moodle- verificar TeamsCada X minutos:- process_mail_queue
```

## Rate limit / límite por tanda

Esto es clave. No lo resolvería solo con “sleep”.

Cada proceso tendría configuración en base:

```
process_typeenabledinterval_minutesmax_students_per_runmax_tasks_per_runmax_requests_per_minuteconcurrency
```

Ejemplo:

```
sync_aspirantes:  cada: 2 horas  max_students_per_run: 100  max_requests_per_minute: 30
```

## Workers separados

No pondría todo en un único worker.

```
worker-utiworker-teamsworker-moodleworker-mailworker-default
```

Así podés controlar carga:

```
Teams lento → no frena correosMoodle caído → no frena UTIMail masivo → no bloquea enrolamientos
```

## Arquitectura final propuesta

```
nginx├─ /           → VueJS└─ /api        → API Lucyapi└─ FastAPI/Djangoscheduler└─ genera procesos periódicosworker-uti└─ consulta UTIworker-teams└─ crea/verifica cuentas Teamsworker-moodle└─ enrola/verifica Moodleworker-mail└─ envía correospostgres└─ estado, auditoría, configuraciónredis└─ broker de colas
```

## FastAPI o Django

Acá te diría:

### Si querés panel administrativo rápido:

**Django**

Porque ya trae:

```
adminusuariosrolespermisosORMmigracionesformularios internos
```

### Si querés API más liviana y moderna:

**FastAPI**

Pero vas a armar más cosas.

## Mi elección concreta para Lucy

Con todo lo que describiste:

# Django + Celery + VueJS

No FastAPI.

Porque Lucy tiene:

```
adminrolesusuarios internosformulariostablas internasprocesos programadoscolasauditoríareportes
```

Django te da mejor base administrativa que FastAPI, y Celery te da el motor de tareas.
