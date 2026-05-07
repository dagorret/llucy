## Enfoque

Esto no es solo una aplicación administrativa. Es un sistema que:

- consulta fuentes externas de forma periódica
- genera acciones
- crea tareas jerárquicas
- procesa con límites
- reintenta
- audita
- respeta rate limits
- encadena tareas padre/hijo

Eso se comporta como un **motor de procesos**, no como un CRUD tradicional.

---

## Modelo conceptual

No pensar solo en “jobs”.

Pensar en:

```
Proceso └─ Acción padre     └─ Acción hija         └─ Acción nieta
```

Ejemplo:

```
Aspirante detectado└─ Crear cuenta Teams   └─ Enrolar en Moodle      └─ Enviar correo
```

---

## Estado de cada tarea

```
pendingblockedrunningsuccessfailedretryingcancelled
```

Con dependencias:

```
parent_task_iddepends_on_task_id
```

---

## Modelo de datos

Tablas principales:

```
studentsexternal_sourcessync_runsactionsaction_taskstask_attemptsmail_queuecoursesenrollmentsintegration_logs
```

Tabla central:

```
action_tasks├─ id├─ action_id├─ parent_id├─ student_id├─ type├─ status├─ priority├─ payload├─ result├─ error├─ attempts├─ max_attempts├─ run_after├─ started_at├─ finished_at└─ created_at
```

---

## Scheduler

Procesos programados:

```
Cada X horas:- sync_prescriptos- sync_aspirantes- sync_alumnosCada X horas:- sync_materias_cuatrimestre- generar enrolamientos Moodle- verificar TeamsCada X minutos:- process_mail_queue
```

---

## Control de carga (clave)

No usar solo `sleep`.

Definir en base de datos:

```
process_typeenabledinterval_minutesmax_students_per_runmax_tasks_per_runmax_requests_per_minuteconcurrency
```

Ejemplo:

```
sync_aspirantes- cada: 2 horas- max_students_per_run: 100- max_requests_per_minute: 30
```

---

## Workers separados

Separar por tipo:

```
worker-utiworker-teamsworker-moodleworker-mailworker-default
```

Ventaja:

```
Teams lento → no frena correosMoodle caído → no frena UTIMail masivo → no bloquea enrolamientos
```

---

## Arquitectura

```
nginx├─ /           → VueJS└─ /api        → backendbackend└─ Djangoscheduler└─ genera procesos periódicosworkers├─ uti├─ teams├─ moodle└─ mailpostgres└─ estado, auditoría, configuraciónredis└─ broker de colas
```

---

## Elección de framework

### FastAPI

- más liviano
- más flexible
- más trabajo para armar admin, auth, roles

### Django

- admin listo
- usuarios y permisos incluidos
- ORM sólido
- formularios internos
- más rápido para construir la parte administrativa

---

## Decisión

Para este sistema:

```
PythonDjangoCeleryRedisPostgreSQLVueJSNginxPodman
```

---

## 
