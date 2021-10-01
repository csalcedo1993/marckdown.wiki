# **Menu**

*Por mejorar desde perspectiva funcional*

- [**Menu**](#menu)
- [**Operaciones**](#operaciones)
  - [**ServiceInformation**](#serviceinformation)
    - [**Get Config by Domain and Service Information**](#get-config-by-domain-and-service-information)
      - [**Tipo Petición Rest**](#tipo-petición-rest)
      - [**Request Rest**](#request-rest)
      - [**Parámetros**](#parámetros)
      - [**Response Rest**](#response-rest)
    - [**Update Config by Domain and Service Information**](#update-config-by-domain-and-service-information)
      - [**Tipo Petición Rest**](#tipo-petición-rest-1)
      - [**Request Rest**](#request-rest-1)
      - [**Parámetros**](#parámetros-1)
      - [**Response Rest**](#response-rest-1)
    - [**Delete Config by Domain and Service Information**](#delete-config-by-domain-and-service-information)
      - [**Tipo Petición Rest**](#tipo-petición-rest-2)
      - [**Request Rest**](#request-rest-2)
      - [**Parámetros**](#parámetros-2)
      - [**Response Rest**](#response-rest-2)
    - [**Get All Config by Domain and Service Information**](#get-all-config-by-domain-and-service-information)
      - [**Tipo Petición Rest**](#tipo-petición-rest-3)
      - [**Request Rest**](#request-rest-3)
      - [**Parámetros**](#parámetros-3)
      - [**Response Rest**](#response-rest-3)
    - [**Create Config by Domain and Service Information**](#create-config-by-domain-and-service-information)
      - [**Tipo Petición Rest**](#tipo-petición-rest-4)
      - [**Request Rest**](#request-rest-4)
      - [**Parámetros**](#parámetros-4)
      - [**Response Rest**](#response-rest-4)
    - [**Reload Service Information**](#reload-service-information)
      - [**Tipo Petición Rest**](#tipo-petición-rest-5)
      - [**Request Rest**](#request-rest-5)
      - [**Parámetros**](#parámetros-5)
      - [**Response Rest**](#response-rest-5)
  - [**Tasks**](#tasks)
    - [**Stop Task**](#stop-task)
      - [**Tipo Petición Rest**](#tipo-petición-rest-6)
      - [**Request Rest**](#request-rest-6)
      - [**Parámetros**](#parámetros-6)
      - [**Response Rest**](#response-rest-6)
    - [**Status Task**](#status-task)
      - [**Tipo Petición Rest**](#tipo-petición-rest-7)
      - [**Request Rest**](#request-rest-7)
      - [**Parámetros**](#parámetros-7)
      - [**Response Rest**](#response-rest-7)
    - [**Start Task**](#start-task)
      - [**Tipo Petición Rest**](#tipo-petición-rest-8)
      - [**Request Rest**](#request-rest-8)
      - [**Parámetros**](#parámetros-8)
      - [**Response Rest**](#response-rest-8)
    - [**Reload Task**](#reload-task)
      - [**Tipo Petición Rest**](#tipo-petición-rest-9)
      - [**Request Rest**](#request-rest-9)
      - [**Parámetros**](#parámetros-9)
    - [**Response Rest**](#response-rest-9)
  - [**Cache**](#cache)
    - [**Clear Cache**](#clear-cache)
      - [**Tipo Petición Rest**](#tipo-petición-rest-10)
      - [**Request Rest**](#request-rest-10)
      - [**Parámetros**](#parámetros-10)
      - [**Response Rest**](#response-rest-10)
  - [**Domain Information**](#domain-information)
    - [**Get All DomainInformation**](#get-all-domaininformation)
      - [**Tipo Petición Rest**](#tipo-petición-rest-11)
      - [**Request Rest**](#request-rest-11)
      - [**Response Rest**](#response-rest-11)
  - [**KPI**](#kpi)
    - [**Update KPI**](#update-kpi)
      - [**Tipo Petición Rest**](#tipo-petición-rest-12)
      - [**Request Rest**](#request-rest-12)
      - [**Parámetros**](#parámetros-11)
      - [**Response Rest**](#response-rest-12)
    - [**Delete KPI**](#delete-kpi)
      - [**Tipo Petición Rest**](#tipo-petición-rest-13)
        - [**Request Rest**](#request-rest-13)
        - [**Parámetros**](#parámetros-12)
      - [**Response Rest**](#response-rest-13)
    - [**Get KPI**](#get-kpi)
      - [**Tipo Petición Rest**](#tipo-petición-rest-14)
      - [**Request Rest**​](#request-rest-14)
      - [**Parámetros**](#parámetros-13)
      - [**Response Rest**](#response-rest-14)
    - [**Get KPI by Filters**](#get-kpi-by-filters)
      - [**Tipo Petición Rest**](#tipo-petición-rest-15)
      - [**Request Rest**](#request-rest-15)
      - [**Parámetros**](#parámetros-14)
      - [**Response Rest**](#response-rest-15)
    - [**Get KPI by name**](#get-kpi-by-name)
      - [**Tipo Petición Rest**](#tipo-petición-rest-16)
      - [**Request Rest**](#request-rest-16)
      - [**Parámetros**](#parámetros-15)
      - [**Response Rest**](#response-rest-16)

# **Operaciones**

## **ServiceInformation**

### **Get Config by Domain and Service Information**
Obtiene Todos los service information relacionados a los filtros enviados
#### **Tipo Petición Rest**
GET
#### **Request Rest**

#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|
```
​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}
```

#### **Response Rest**
```json
{
  "status": "OK",
  "message": "string",
  "data": [
    {
      "domainInformation": "string",
      "serviceInformation": "string",
      "description": "string",
      "pathMassInsertFile": "/path",
      "cronExpression": "0 0 0 1 1 ?",
      "applyMassInsertOnCreate": "YES",
      "applyTimerExecutionOnCreate": "YES",
      "applyRemoval": "YES",
      "lastResource": "string",
      "minFileSize": 0,
      "timerStatus": "A",
      "status": "A",
      "statusKpi": "A",
      "kpiUmbralLoadErrors": 0,
      "kpiUmbralValidationErrors": 0,
      "kpiUmbralTestErrors": 0,
      "kpiUrlTest": "string",
      "domainExpireDate": "2021-07-22T22:06:00.383Z",
      "dataExpireTime": 100,
      "dataExpireType": "MINUTES",
      "aproxExecutionInterval": 0
    }
  ]
}
```
### **Update Config by Domain and Service Information**
Actualiza el service information relacionados a los filtros enviados
#### **Tipo Petición Rest**
PUT
#### **Request Rest**
#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|

​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}
```json
{
  "domainInformation": "string",
  "serviceInformation": "string",
  "description": "string",
  "pathMassInsertFile": "/path",
  "cronExpression": "0 0 0 1 1 ?",
  "applyMassInsertOnCreate": "YES",
  "applyTimerExecutionOnCreate": "YES",
  "applyRemoval": "YES",
  "lastResource": "string",
  "minFileSize": 0,
  "timerStatus": "A",
  "status": "A",
  "statusKpi": "A",
  "kpiUmbralLoadErrors": 0,
  "kpiUmbralValidationErrors": 0,
  "kpiUmbralTestErrors": 0,
  "kpiUrlTest": "string",
  "domainExpireDate": "2021-07-22T22:22:39.546Z",
  "dataExpireTime": 100,
  "dataExpireType": "MINUTES",
  "aproxExecutionInterval": 0
}
```

#### **Response Rest**
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```
### **Delete Config by Domain and Service Information**
Elimina el service information relacionados a los filtros enviados
#### **Tipo Petición Rest**
DELETE
#### **Request Rest**

#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|

```
​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}
```

#### **Response Rest**
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```
### **Get All Config by Domain and Service Information**
Otiene todos los service information relacionado al filtro enviado
#### **Tipo Petición Rest**
GET
#### **Request Rest**
#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|

```
​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation
```

#### **Response Rest**
```json
{
  "status": "OK",
  "message": "string",
  "data": [
    {
      "domainInformation": "string",
      "serviceInformation": "string",
      "description": "string",
      "pathMassInsertFile": "/path",
      "cronExpression": "0 0 0 1 1 ?",
      "applyMassInsertOnCreate": "YES",
      "applyTimerExecutionOnCreate": "YES",
      "applyRemoval": "YES",
      "lastResource": "string",
      "minFileSize": 0,
      "timerStatus": "A",
      "status": "A",
      "statusKpi": "A",
      "kpiUmbralLoadErrors": 0,
      "kpiUmbralValidationErrors": 0,
      "kpiUmbralTestErrors": 0,
      "kpiUrlTest": "string",
      "domainExpireDate": "2021-07-22T22:31:02.123Z",
      "dataExpireTime": 100,
      "dataExpireType": "MINUTES",
      "aproxExecutionInterval": 0
    }
  ]
}
```
### **Create Config by Domain and Service Information**
Crea service information relacionados al filtro enviado
#### **Tipo Petición Rest**
POST
#### **Request Rest**
#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|

​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation

```json
{
  "domainInformation": "string",
  "serviceInformation": "string",
  "description": "string",
  "pathMassInsertFile": "/path",
  "cronExpression": "0 0 0 1 1 ?",
  "applyMassInsertOnCreate": "YES",
  "applyTimerExecutionOnCreate": "YES",
  "applyRemoval": "YES",
  "lastResource": "string",
  "minFileSize": 0,
  "timerStatus": "A",
  "status": "A",
  "statusKpi": "A",
  "kpiUmbralLoadErrors": 0,
  "kpiUmbralValidationErrors": 0,
  "kpiUmbralTestErrors": 0,
  "kpiUrlTest": "string",
  "domainExpireDate": "2021-07-22T22:32:11.006Z",
  "dataExpireTime": 100,
  "dataExpireType": "MINUTES",
  "aproxExecutionInterval": 0
}
```

#### **Response Rest**
Es obligatorio ingresar el parámetro domainInformation
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```
### **Reload Service Information**
Realiza la recarga del ServiceInformation el service information relacionados a los filtros enviados
#### **Tipo Petición Rest**
GET
#### **Request Rest**
#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|

```
​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}​/data​/load
```

#### **Response Rest**
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```


## **Tasks**
### **Stop Task**
Detiene una tarea en ejecución.
#### **Tipo Petición Rest**
POST
#### **Request Rest**
```
​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}​/task​/stop
```

#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|


#### **Response Rest**
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```

### **Status Task**
Devuelve el estado de una tarea.
#### **Tipo Petición Rest**
POST
#### **Request Rest**
```
http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}​/task​/status
```

#### **Parámetros**

| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|


#### **Response Rest**
```json
{
  "status": "OK",
  "message": "string",
  "data": {
    "domainInformation": "string",
    "serviceInformation": "string",
    "jobs": [
      {
        "name": "string",
        "status": "RUNNING",
        "triggers": 0,
        "cronExpression": "dd/MM/yyyy HH:mm:ss.SSSZ",
        "lastExecution": "2021-07-22T22:53:48.408Z",
        "nextExecution": "2021-07-22T22:53:48.408Z",
        "finalExecution": "2021-07-22T22:53:48.408Z"
      }
    ]
  }
}
```
### **Start Task**
Inicia una tarea.
#### **Tipo Petición Rest**
POST
#### **Request Rest**
```
​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}​/task​/start
```

#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|

#### **Response Rest**
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```

### **Reload Task**
Recarga una tarea existente.
#### **Tipo Petición Rest**
POST
#### **Request Rest**
```
​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}​/task​/reload
```

#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|


### **Response Rest**
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```

## **Cache**

### **Clear Cache**
Realiza la recarga del caché de la aplicación.
#### **Tipo Petición Rest**
POST
#### **Request Rest**
```
​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/cache​/clear
```

#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|


#### **Response Rest**
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```


## **Domain Information**

### **Get All DomainInformation**
Esta operación permite obtener todos los dominios. El tipo de dato que recibe el servicio se lo presenta en la columna TIPO. 

#### **Tipo Petición Rest**
GET
#### **Request Rest**
```
http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation
```

#### **Response Rest**
```json
{
  "attentionDate": "2021-07-22T17:02:54.678-0500",
  "status": "OK",
  "code": 0,
  "message": "Succesful Transaction",
  "data": [
    {
      "_id": "device-homologated",
      "domainInformation": "device",
      "serviceInformation": "homologated",
      "description": "Dispositivos Homologados",
      "pathMassInsertFile": "/bulkInsertFiles/deviceHomologated.txt",
      "cronExpression": "0/30 * * * * ?",
      "applyMassInsertOnCreate": "NO",
      "applyTimerExecutionOnCreate": "YES",
      "applyRemoval": "YES",
      "lastResource": null,
      "minFileSize": null,
      "timerStatus": "A",
      "status": "A",
      "statusKpi": "A",
      "kpiUmbralLoadErrors": null,
      "kpiUmbralValidationErrors": null,
      "kpiUmbralTestErrors": null,
      "kpiUrlTest": null,
      "domainExpireDate": null,
      "dataExpireTime": null,
      "dataExpireType": null,
      "aproxExecutionInterval": 30000
    },
    {
      "_id": "ContentManagement-Blacklist",
      "domainInformation": "ContentManagement",
      "serviceInformation": "Blacklist",
      "description": "Blacklist ContentManagement",
      "pathMassInsertFile": "/bulkInsertFiles/data.txt",
      "cronExpression": "0 11 12 * * ?",
      "applyMassInsertOnCreate": "NO",
      "applyTimerExecutionOnCreate": "NO",
      "applyRemoval": null,
      "lastResource": null,
      "minFileSize": null,
      "timerStatus": null,
      "status": "A",
      "statusKpi": null,
      "kpiUmbralLoadErrors": null,
      "kpiUmbralValidationErrors": null,
      "kpiUmbralTestErrors": null,
      "kpiUrlTest": null,
      "domainExpireDate": null,
      "dataExpireTime": null,
      "dataExpireType": null,
      "aproxExecutionInterval": 86400000
    }
  ]
}
```

## **KPI**
### **Update KPI**
Esta operación permite actualizar informacion de KPI
#### **Tipo Petición Rest**
PUT
#### **Request Rest**
​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}​/kpi​/{kpi}

#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|
|kpi|Nombre del KPI a filtrar|

```json
{
  "name": "string",
  "domainInformation": "string",
  "serviceInformation": "string",
  "jsonPathExpression": "string",
  "status": "A",
  "validationType": "K"
}
```

#### **Response Rest**
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```
### **Delete KPI**
Esta operación permite eliminar el KPI
#### **Tipo Petición Rest**
DELETE
##### **Request Rest**
```
​http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}​/kpi​/{kpi}
```

##### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|
|kpi|Nombre del KPI a filtrar|


#### **Response Rest**
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```
### **Get KPI**
Esta operación permite obtener el KPI
#### **Tipo Petición Rest**
GET

#### **Request Rest**​
```
http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}​/kpi
```

#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|


#### **Response Rest**
```json
{
   "status": "OK",
   "message": "Transaction Succesful"
}
```

### **Get KPI by Filters**
Esta operación permite obtener el KPI por los filtros enviados
#### **Tipo Petición Rest**
POST
#### **Request Rest**
```
http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}​/kpi
```

#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|

​
```json
{
  "name": "string",
  "domainInformation": "string",
  "serviceInformation": "string",
  "jsonPathExpression": "string",
  "status": "A",
  "validationType": "K"
}
```

#### **Response Rest**
```json
{
  "status": "OK",
  "message": "string",
  "data": [
    {
      "name": "string",
      "domainInformation": "string",
      "serviceInformation": "string",
      "jsonPathExpression": "string",
      "status": "A",
      "validationType": "K"
    }
  ]
}
```

### **Get KPI by name**
Esta operación permite obtener el KPI por el nombre del KPI
#### **Tipo Petición Rest**
GET
#### **Request Rest**
#### **Parámetros**
| Parámetro | Descripción |
|:---------:|-----------|
|domainInformation|Nombre del dominio de informacion a filtrar|
|serviceInformation|Nombre del servicio de informacion a filtrar|
|name|Nombre del KPI a filtrar|
```
http://SERVER_IP:SERVER_PORT/inmemoryeis​/v2​/admin​/domainInformation​/{domainInformation}​/serviceInformation​/{serviceInformation}​/kpi​/{name}
```

#### **Response Rest**
```json
{
  "status": "OK",
  "message": "string",
  "data": [
    {
      "name": "string",
      "domainInformation": "string",
      "serviceInformation": "string",
      "jsonPathExpression": "string",
      "status": "A",
      "validationType": "K"
    }
  ]
}
```
​

