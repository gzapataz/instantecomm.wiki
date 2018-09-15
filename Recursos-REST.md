| Recurso | HTTP method | URL |Parametros Entrada|
| ------------- |:-------------:|:-------------:|:-------------:|
|Listar personas|GET|http[s]://url_servidor:[puerto]/persons/||
|Crear persona|POST|http[s]://url_servidor:[puerto]/persons/|{
    "_id":"ASSS44455vc",
    "initialDate": "2018-09-12T05:00:00.000Z",
    "finalDate": "2018-09-12T06:00:00.000Z",
    "durationTime": 1,
    "status": "Agendada",
    "client": "5b986a57843030601ca3db1a",
    "professional": "5b986c2e6775906044a08d5e",
    "service": "5b95e37e5837d923570f4ed9",
    "title": "Cita Nueva"    
}|
|Listar clientes|GET|http[s]://url_servidor:[puerto]/clients/|
|Listar cliente por email|GET|http[s]://url_servidor:[puerto]/clients/?email=[email]|
|Crear cliente|POST|http[s]://url_servidor:[puerto]/clients/|
|Buscar cliente por _id|GET|http[s]://url_servidor:[puerto]/clients/:_id|
|Listar clínicas|GET|http[s]://url_servidor:[puerto]/clinics/|
|Crear clínica|POST|http[s]://url_servidor:[puerto]/clinics/|
|Asociar profesional a clínica|POST|http[s]://url_servidor:[puerto]/clinics/professional/|
|Buscar clínica por _id|GET|http[s]://url_servidor:[puerto]/clinics/:_id|
|Listar profesionales|GET|http[s]://url_servidor:[puerto]/professionals/|
|Crear profesional|POST|http[s]://url_servidor:[puerto]/professionals/|
|Buscar profesional por email|GET|http[s]://url_servidor:[puerto]/professionals/?email=[email]|
|Buscar profesional por _id|GET|http[s]://url_servidor:[puerto]/professionals/:_id|
|Listar servicios|GET|http[s]://url_servidor:[puerto]/services/|
|Crear servicio|POST|http[s]://url_servidor:[puerto]/services/|
|Buscar servicio por _id|GET|http[s]://url_servidor:[puerto]/services/:_id|
|Listar citas|GET|http[s]://url_servidor:[puerto]/appointments/|
|Crear cita|POST|http[s]://url_servidor:[puerto]/appointments/|
|Buscar cita por _id|GET|http[s]://url_servidor:[puerto]/appointments/:_id|
|Listar todas las agendas de profesionales|GET|http[s]://url_servidor:[puerto]/professionalsSchedule/|
|Crear nueva agenda|POST|http[s]://url_servidor:[puerto]/professionalsSchedule/|
|Buscar agenda por _id|GET|http[s]://url_servidor:[puerto]/professionalsSchedule/:_id|
|Asociar cita a agenda|GET|http[s]://url_servidor:[puerto]/professionalsSchedule/appointment/|