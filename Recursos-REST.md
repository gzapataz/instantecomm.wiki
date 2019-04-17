### Recursos Sprint 2

| Recurso | HTTP method | URL |Parametros Entrada|
| ------------- |:-------------:|-------------|-------------|
|Listar personas|GET|http[s]://url_servidor:[puerto]/persons/||
|Crear persona|POST|http[s]://url_servidor:[puerto]/persons/|{"personName": {"firstName": "[cadena de texto]","lastName": "[cadena de texto]"},"idType": "[valor del enum de tipo IdType]","gender": "[valor del enum de tipo gender]","email": "[cadena de texto]","phone": [cadena de texto],"mobile": [cadena de texto],"birthdate" : "[YYYY-MM-ddTHH:mm:ss.SSSZ]","identification" : "[cadena de texto]"}|
|Listar clientes|GET|http[s]://url_servidor:[puerto]/clients/||
|buscar cliente por email|GET|http[s]://url_servidor:[puerto]/clients/?email=[email]||
|Crear cliente|POST|http[s]://url_servidor:[puerto]/clients/|{"personName": {"firstName": "[cadena de texto]","lastName": "[cadena de texto]"},"idType": "[valor del enum de tipo IdType]","gender": "[valor del enum de tipo gender]","email": "[cadena de texto]","phone": [cadena de texto],"mobile": [cadena de texto],"birthdate" : "[YYYY-MM-ddTHH:mm:ss.SSSZ]","identification" : "[cadena de texto]", "status" : "[valor del enum de tipo ActivationState]"}|
|Buscar cliente por _id|GET|http[s]://url_servidor:[puerto]/clients/:_id||
|Listar clínicas|GET|http[s]://url_servidor:[puerto]/clinics/||
|Crear clínica|POST|http[s]://url_servidor:[puerto]/clinics/|{"clinicName": "[cadena de texto con nombre de la clínica]","clinicPhone": [cadena de texto con teléfono de la clínica],"clinicAddress": "[cadena de texto con dirección de la clínica]","clinicBanner": "url de la imagen banner de la clínica"}||
|Asociar profesional a clínica|POST|http[s]://url_servidor:[puerto]/clinics/professional/|{"email": "Correo del profesional","_id": "UID de la clínica"}|
|Buscar clínica por _id|GET|http[s]://url_servidor:[puerto]/clinics/:_id||
|Listar profesionales|GET|http[s]://url_servidor:[puerto]/professionals/||
|Buscar profesional por email|GET|http[s]://url_servidor:[puerto]/professionals/?email=[email]||
|Buscar profesional por uid|GET|http[s]://url_servidor:[puerto]/professionals/?uid=[uid]||
|Buscar profesional por _id|GET|http[s]://url_servidor:[puerto]/professionals/:_id||
|Listar servicios|GET|http[s]://url_servidor:[puerto]/services/||
|Crear servicio|POST|http[s]://url_servidor:[puerto]/services/|{"name": "[cadena de texto nombre del servicio]","averageTime" : [Entero positivo, duración de la cita],"description": "[Cadena de texto descripción del servicio]"}|
|Buscar servicio por _id|GET|http[s]://url_servidor:[puerto]/services/:_id||
|Listar citas|GET|http[s]://url_servidor:[puerto]/appointments/||
|Crear cita|POST|http[s]://url_servidor:[puerto]/appointments/|{ "idAppointment":"[_id de la cita]","initialDate": "[YYYY-MM-ddTHH:mm:ss.SSSZ]","finalDate": "[YYYY-MM-ddTHH:mm:ss.SSSZ]","durationTime": [Número entero positivo fracción de 15 minutos],"status": "[Enum AppointmentStatus]","client": "[UUID único del cliente]","professional": "[UUID único del profesional]","service": "[UUID único del servicio]","title": "[Cadena de texto]"}|
|Buscar cita por _id|GET|http[s]://url_servidor:[puerto]/appointments/:_id||
|Listar todas las agendas de profesionales|GET|http[s]://url_servidor:[puerto]/professionalsSchedule/||
|Crear nueva agenda|POST|http[s]://url_servidor:[puerto]/professionalsSchedule/|{}|
|Buscar agenda por _id|GET|http[s]://url_servidor:[puerto]/professionalsSchedule/:_id|
|Asociar cita a agenda|POST|http[s]://url_servidor:[puerto]/professionalsSchedule/appointment/|{"idSchedule": "[objeto de tipo ObjectId, identificador de la agenda]", "startTime": "[YYYY-MM-ddTHH: mm: ss.SSSZ]", "endTime": "[YYYY-MM-ddTHH: mm: ss. SSSZ]","durationTime": [Número entero positivo fracción de 15 minutos],"status":"[Enum AppointmentStatus]","client":"[UUID único del cliente]"," professional ":"[UUID único del profesional]","service":"[UUID único del servicio]","title":"[Cadena de texto]"}|

### Recursos Sprint 3

| Recurso | HTTP method | URL |Parametros Entrada|
| ------------- |:-------------:|-------------|-------------|
|Actualizar cita|PUT|http[s]://url_servidor:[puerto]/appointments/:_id/|{"startTime": "[YYYY-MM-ddTHH: mm: ss.SSSZ]", "endTime": "[YYYY-MM-ddTHH: mm: ss.SSSZ]", "durationTime": [Número entero positivo fracción de 15 minutos], "status": "[Enum AppointmentStatus]", "title": "[Cadena de texto]", "service": "[UUID único del servicio]"}|
|Actualizar cita de una agenda|PUT|http[s]://url_servidor:[puerto]/professionalsSchedule/appointment/|{"_id": "[_id de la cita]", "startTime": "[YYYY-MM-ddTHH: mm: ss.SSSZ]", "endTime": "[YYYY-MM-ddTHH: mm: ss.SSSZ]", "durationTime": [Número entero positivo fracción de 15 minutos], "status": "[Enum AppointmentStatus]", "title": "[Cadena de texto]", "service": "[UUID único del servicio]"}|
|Listar servicios de un profesional|GET|http[s]://url_servidor:[puerto]/professionals/:uid/services||
|Buscar agenda diaria, semanal, mensual o anual por uid del profesional|GET|http[s]://url_servidor:[puerto]/professionals/:uid/professionalsSchedule/appointments/?startTime=[fecha inicio]&endTime=[FechaFinal]|
|Listar clientes de un profesional|GET|http[s]://url_servidor:[puerto]/professionals/:uid/clients/|
|Listar excepciones en la agenda de un profesional|GET|http[s]://url_servidor:[puerto]/professionals/:uid/professionalsSchedule/exceptions|
|Creación de un cliente y asociación a un profesional|POST|http[s]://url_servidor:[puerto]/professionals/:uid/clients/|{"personName": {"firstName": "[Primer nombre]","lastName": "[Segundo nombre]"}, "idType": "[enum tipo de identificación]","identification": "[identificación]","gender": "[Femenino ó Masculino]","email": "[Correo electrónico]","phone": "[telefono fijo]","mobile": "[Telefono celular]", "channels": ["canal1","canal2"]}|

### Recursos Sprint 4

| Recurso | HTTP method | URL |Parametros Entrada|
| ------------- |:-------------:|-------------|-------------|
|Crear profesional|POST|http[s]://url_servidor:[puerto]/professionals/|{"personName": {"firstName": "[cadena de texto primer nombre]","lastName": "[cadena de texto apellido]"},"idType": "[valor del enum de tipo IdType]", "gender": "[valor del enum de tipo gender]","email": "[cadena de texto correo del profesional]","identification": "[cadena de texto con identificación]","phone": [cadena de texto teléfono del profesional],"mobile": [cadena de texto teléfono móvil del profesional],"birthdate" : "[YYYY-MM-ddTHH:mm:ss.SSSZ]","status" : "[valor del enum de tipo ActivationState]", "professionalSchedule": "[UID de la agenda del profesional]", "uid": "[Cadena clave única de autenticación]", "startHour": "[Hora inicio jornada]", "endHour": "[Hora fin jornada]"}|
|Creación de un servicio y asociación a un profesional|POST|http[s]://url_servidor:[puerto]/professionals/:uid/services/|{"name": "[Nombre del servicio]","averageTime" : [duración del procedimiento],"description": "[Descripción del servicio]","serviceValue": [Valor del procedimiento]}|
|Actualizar profesional|PUT|http[s]://url_servidor:[puerto]/professionals/|{"personName": {"firstName": "[cadena de texto primer nombre]","lastName": "[cadena de texto apellido]"},"idType": "[valor del enum de tipo IdType]","identification":"[cadena de texto con identificación]","gender": "[valor del enum de tipo gender]","birthdate" : "[YYYY-MM-ddTHH:mm:ss.SSSZ]","phone":  [cadena de texto teléfono móvil del profesional],"mobile": [cadena de texto teléfono móvil del profesional],"startHour": "[Hora inicio jornada]", "endHour": "[Hora fin jornada]","uid":"[Cadena clave única de autenticación]"}|
|Actualización de un servicio asociado a un profesional|PUT|http[s]://url_servidor:[puerto]/professionals/:uid/services/|{"_id":"[Identificador único del servicio]" "name": "[Nombre del servicio]","averageTime" : [duración del procedimiento],"description": "[Descripción del servicio]","serviceValue": [Valor del procedimiento]}|
|Actualización de un cliente asociado a un profesional|PUT|http[s]://url_servidor:[puerto]/professionals/:uid/clients/|{"_id":"[_id del cliente a actualizar]", "personName": {"firstName": "[Primer nombre]","lastName": "[Segundo nombre]"}, "idType": "[enum tipo de identificación]","identification": "[identificación]","gender": "[Femenino ó Masculino]", "phone": "[telefono fijo]","mobile": "[Telefono celular]", "channels": ["canal1","canal2"]}|
|Eliminación de un cliente y su información asociada|DELETE|http[s]://url_servidor:[puerto]/professionals/:uid||
|Eliminación de un servicio de un profesional dado su :_id|DELETE|http[s]://url_servidor:[puerto]/professionals/:uid/services/:_id||
|Eliminación de un cliente de un profesional dado su _id|DELETE|http[s]://url_servidor:[puerto]/professionals/:uid/clients/:_id||


