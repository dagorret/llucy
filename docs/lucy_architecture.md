# Lucy - Arquitectura y Enfoque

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

Eso se comporta como un motor de procesos, no como un CRUD tradicional.

## Modelo conceptual

Proceso  
 └─ Acción padre  
     └─ Acción hija  
         └─ Acción nieta  

Ejemplo:

Aspirante detectado  
└─ Crear cuenta Teams  
   └─ Enrolar en Moodle  
      └─ Enviar correo  

## Estado de cada tarea

- pending  
- blocked  
- running  
- success  
- failed  
- retrying  
- cancelled  

Dependencias:

- parent_task_id  
- depends_on_task_id  

## Modelo de datos

Tablas principales:

- students  
- external_sources  
- sync_runs  
- actions  
- action_tasks  
- task_attempts  
- mail_queue  
- courses  
- enrollments  
- integration_logs  

### Tabla central: action_tasks

- id  
- action_id  
- parent_id  
- student_id  
- type  
- status  
- priority  
- payload  
- result  
- error  
- attempts  
- max_attempts  
- run_after  
- started_at  
- finished_at  
- created_at  

## Scheduler

Cada X horas:

- sync_prescriptos  
- sync_aspirantes  
- sync_alumnos  

Cada X horas:

- sync_materias_cuatrimestre  
- generar enrolamientos Moodle  
- verificar Teams  

Cada X minutos:

- process_mail_queue  

## Control de carga

Configuración en base:

- process_type  
- enabled  
- interval_minutes  
- max_students_per_run  
- max_tasks_per_run  
- max_requests_per_minute  
- concurrency  

Ejemplo:

sync_aspirantes  
- cada: 2 horas  
- max_students_per_run: 100  
- max_requests_per_minute: 30  

## Workers

- worker-uti  
- worker-teams  
- worker-moodle  
- worker-mail  
- worker-default  

Ventajas:

- Teams lento → no frena correos  
- Moodle caído → no frena UTI  
- Mail masivo → no bloquea enrolamientos  

## Arquitectura

nginx  
├─ / → VueJS  
└─ /api → backend  

backend → Django  

scheduler → procesos periódicos  

workers → especializados  

postgres → estado y auditoría  

redis → colas  

## Elección

FastAPI: liviano pero más trabajo  
Django: admin listo, usuarios, ORM  

## Decisión final

- Python  
- Django  
- Celery  
- Redis  
- PostgreSQL  
- VueJS  
- Nginx  
- Podman  

## Conclusión

Sistema orientado a procesos → Django + Celery es la base correcta.
