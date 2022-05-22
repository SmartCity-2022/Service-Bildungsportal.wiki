<!-- Generator: Widdershins v4.0.1 -->

<h1 id="bildungsportal">Bildungsportal v0.0.1</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

<h1 id="bildungsportal-institution">institution</h1>

Access to Institutions

## allInstitutions

<a id="opIdallInstitutions"></a>

`GET /institution`

*Returns all available institution*

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "name": "string"
  }
]
```

<h3 id="allinstitutions-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="allinstitutions-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[InstitutionProperties](#schemainstitutionproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» name|string(string)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createInstitution

<a id="opIdcreateInstitution"></a>

`POST /institution`

*Creates a new institution*

> Body parameter

```json
{
  "name": "string"
}
```

<h3 id="createinstitution-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Institution](#schemainstitution)|true|New institution to be created|

<h3 id="createinstitution-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Institution created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## singleInstitution

<a id="opIdsingleInstitution"></a>

`GET /institution/{id}`

*Returns specific institution*

<h3 id="singleinstitution-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of institution|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "name": "string"
}
```

<h3 id="singleinstitution-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|[Institution](#schemainstitution)|

<aside class="success">
This operation does not require authentication
</aside>

## updateInstitution

<a id="opIdupdateInstitution"></a>

`PATCH /institution/{id}`

*Updates an institution*

> Body parameter

```json
{
  "name": "string"
}
```

<h3 id="updateinstitution-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of institution|
|body|body|[InstitutionProperties](#schemainstitutionproperties)|true|New institution to be created|

<h3 id="updateinstitution-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Institution updated|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Institution not found|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="bildungsportal-location">location</h1>

Access to Locations

## allLocationsOfInstitution

<a id="opIdallLocationsOfInstitution"></a>

`GET /institution/{id}/location`

*Returns all location of specific institution*

<h3 id="alllocationsofinstitution-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of institution|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "address": "string",
    "zip": "string",
    "city": "string",
    "institutionId": 0
  }
]
```

<h3 id="alllocationsofinstitution-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="alllocationsofinstitution-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[LocationProperties](#schemalocationproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» address|string(string)|false|none|none|
|»» zip|string(string)|false|none|none|
|»» city|string(string)|false|none|none|
|»» institutionId|integer(int64)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createLocationOfInstitution

<a id="opIdcreateLocationOfInstitution"></a>

`POST /institution/{id}/location`

*Creates a new location for specific institution*

> Body parameter

```json
{
  "address": "string",
  "zip": "string",
  "city": "string",
  "institutionId": 0
}
```

<h3 id="createlocationofinstitution-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of institution|
|body|body|[Location](#schemalocation)|true|New location to be created|

<h3 id="createlocationofinstitution-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Location created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## singleLocation

<a id="opIdsingleLocation"></a>

`GET /location/{id}`

*Returns specific location*

<h3 id="singlelocation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of location|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "address": "string",
  "zip": "string",
  "city": "string",
  "institutionId": 0
}
```

<h3 id="singlelocation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|[Location](#schemalocation)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Location not found|None|

<aside class="success">
This operation does not require authentication
</aside>

## updateLocation

<a id="opIdupdateLocation"></a>

`PATCH /location/{id}`

*Updates an location*

> Body parameter

```json
{
  "address": "string",
  "zip": "string",
  "city": "string",
  "institutionId": 0
}
```

<h3 id="updatelocation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of location|
|body|body|[LocationProperties](#schemalocationproperties)|true|Updated location|

<h3 id="updatelocation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Location updated|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Location not found|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="bildungsportal-student">student</h1>

Access to Students

## allStudents

<a id="opIdallStudents"></a>

`GET /student`

*Returns all available student*

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "name": "string"
  }
]
```

<h3 id="allstudents-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="allstudents-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[StudentProperties](#schemastudentproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» name|string(string)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createStudent

<a id="opIdcreateStudent"></a>

`POST /student`

*Creates a new student*

> Body parameter

```json
{
  "name": "string"
}
```

<h3 id="createstudent-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Student](#schemastudent)|true|New student to be created|

<h3 id="createstudent-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Student created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## singleStudent

<a id="opIdsingleStudent"></a>

`GET /student/{id}`

*Returns specific student*

<h3 id="singlestudent-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of student|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "name": "string"
}
```

<h3 id="singlestudent-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|[Student](#schemastudent)|

<aside class="success">
This operation does not require authentication
</aside>

## updateStudent

<a id="opIdupdateStudent"></a>

`PATCH /student/{id}`

*Updates an student*

> Body parameter

```json
{
  "name": "string"
}
```

<h3 id="updatestudent-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of student|
|body|body|[StudentProperties](#schemastudentproperties)|true|Updated student|

<h3 id="updatestudent-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Student updated|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Student not found|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="bildungsportal-education">education</h1>

Access to Educations

## allEducationsOfLocation

<a id="opIdallEducationsOfLocation"></a>

`GET /location/{id}/education`

*Returns all education of specific location*

<h3 id="alleducationsoflocation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of location|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "locationId": 0,
    "title": "string",
    "description": "string"
  }
]
```

<h3 id="alleducationsoflocation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="alleducationsoflocation-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[EducationProperties](#schemaeducationproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» locationId|integer(int64)|false|none|none|
|»» title|string(string)|false|none|none|
|»» description|string(string)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createEducationOfLocation

<a id="opIdcreateEducationOfLocation"></a>

`POST /location/{id}/education`

*Creates a new education for specific education*

> Body parameter

```json
{
  "locationId": 0,
  "title": "string",
  "description": "string"
}
```

<h3 id="createeducationoflocation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of location|
|body|body|[Education](#schemaeducation)|true|New education to be created|

<h3 id="createeducationoflocation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Education created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## singleEducation

<a id="opIdsingleEducation"></a>

`GET /education/{id}`

*Returns specific education*

<h3 id="singleeducation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of education|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "locationId": 0,
  "title": "string",
  "description": "string"
}
```

<h3 id="singleeducation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|[Education](#schemaeducation)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Education not found|None|

<aside class="success">
This operation does not require authentication
</aside>

## updateEducationOfLocation

<a id="opIdupdateEducationOfLocation"></a>

`PATCH /education/{id}`

*Updates an education*

> Body parameter

```json
{
  "locationId": 0,
  "title": "string",
  "description": "string"
}
```

<h3 id="updateeducationoflocation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of education|
|body|body|[EducationProperties](#schemaeducationproperties)|true|Updated education|

<h3 id="updateeducationoflocation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Education updated|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Education not found|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="bildungsportal-qualification">qualification</h1>

Access to Qualifications

## allQualifications

<a id="opIdallQualifications"></a>

`GET /qualification`

*Returns all available qualification*

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "name": "string",
    "description": "string"
  }
]
```

<h3 id="allqualifications-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="allqualifications-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[QualificationProperties](#schemaqualificationproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» name|string(string)|false|none|none|
|»» description|string(string)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createQualification

<a id="opIdcreateQualification"></a>

`POST /qualification`

*Creates a new qualification*

> Body parameter

```json
{
  "name": "string",
  "description": "string"
}
```

<h3 id="createqualification-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Qualification](#schemaqualification)|true|New qualification to be created|

<h3 id="createqualification-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Qualification created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## singleQualification

<a id="opIdsingleQualification"></a>

`GET /qualification/{id}`

*Returns specific qualification*

<h3 id="singlequalification-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of qualification|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "name": "string",
  "description": "string"
}
```

<h3 id="singlequalification-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|[Qualification](#schemaqualification)|

<aside class="success">
This operation does not require authentication
</aside>

## updateQualification

<a id="opIdupdateQualification"></a>

`PATCH /qualification/{id}`

*Updates an qualification*

> Body parameter

```json
{
  "name": "string",
  "description": "string"
}
```

<h3 id="updatequalification-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of qualification|
|body|body|[QualificationProperties](#schemaqualificationproperties)|true|Updated qualification|

<h3 id="updatequalification-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Qualification updated|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Qualification not found|None|

<aside class="success">
This operation does not require authentication
</aside>

## allQualificationsOfEducation

<a id="opIdallQualificationsOfEducation"></a>

`GET /education/{id}/qualification`

*Returns all possible qualifications of specific education*

<h3 id="allqualificationsofeducation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of education|

> Example responses

> 200 Response

```json
[
  0
]
```

<h3 id="allqualificationsofeducation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of qualification ids|Inline|

<h3 id="allqualificationsofeducation-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="bildungsportal-matriculation">matriculation</h1>

Access to Matriculations

## allMatriculationsOfStudent

<a id="opIdallMatriculationsOfStudent"></a>

`GET /student/{id}/matriculation`

*Returns all matriculation of specific student*

<h3 id="allmatriculationsofstudent-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of student|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "studentId": 0,
    "educationId": 0,
    "date": "string"
  }
]
```

<h3 id="allmatriculationsofstudent-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="allmatriculationsofstudent-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[MatriculationProperties](#schemamatriculationproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» studentId|integer(int64)|false|none|none|
|»» educationId|integer(int64)|false|none|none|
|»» date|string(iso8601)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createMatriculationOfStudent

<a id="opIdcreateMatriculationOfStudent"></a>

`POST /student/{id}/matriculation`

*Creates a new matriculation for specific student*

> Body parameter

```json
{
  "studentId": 0,
  "educationId": 0,
  "date": "string"
}
```

<h3 id="creatematriculationofstudent-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of student|
|body|body|[Matriculation](#schemamatriculation)|true|New matriculation to be created|

<h3 id="creatematriculationofstudent-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Matriculation created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## updateMatriculation

<a id="opIdupdateMatriculation"></a>

`PATCH /matriculation/{id}`

*Updates an matriculation*

> Body parameter

```json
{
  "studentId": 0,
  "educationId": 0,
  "date": "string"
}
```

<h3 id="updatematriculation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of matriculation|
|body|body|[MatriculationProperties](#schemamatriculationproperties)|true|Updated matriculation|

<h3 id="updatematriculation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Matriculation updated|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Matriculation not found|None|

<aside class="success">
This operation does not require authentication
</aside>

## allMatriculationsOfEducation

<a id="opIdallMatriculationsOfEducation"></a>

`GET /education/{id}/matriculation`

*Returns all matriculation of specific education*

<h3 id="allmatriculationsofeducation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of education|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "studentId": 0,
    "educationId": 0,
    "date": "string"
  }
]
```

<h3 id="allmatriculationsofeducation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="allmatriculationsofeducation-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[MatriculationProperties](#schemamatriculationproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» studentId|integer(int64)|false|none|none|
|»» educationId|integer(int64)|false|none|none|
|»» date|string(iso8601)|false|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createMatriculationOfEducation

<a id="opIdcreateMatriculationOfEducation"></a>

`POST /education/{id}/matriculation`

*Creates a new matriculation for specific education*

> Body parameter

```json
0
```

<h3 id="creatematriculationofeducation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of education|
|body|body|integer|true|Student id for matriculation|

<h3 id="creatematriculationofeducation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Matriculation created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="bildungsportal-assessment">assessment</h1>

Access to Assessments

## allAssessmentsOfEducation

<a id="opIdallAssessmentsOfEducation"></a>

`GET /education/{id}/assessment`

*Returns all assessment of specific education*

<h3 id="allassessmentsofeducation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of education|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "title": "string",
    "educationId": 0
  }
]
```

<h3 id="allassessmentsofeducation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="allassessmentsofeducation-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[AssessmentProperties](#schemaassessmentproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» title|string(string)|false|none|none|
|»» educationId|integer(int64)|false|read-only|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createAssessmentOfEducation

<a id="opIdcreateAssessmentOfEducation"></a>

`POST /education/{id}/assessment`

*Creates a new assessment for specific education*

> Body parameter

```json
{
  "title": "string"
}
```

<h3 id="createassessmentofeducation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of education|
|body|body|[Assessment](#schemaassessment)|true|New assessment to be created|

<h3 id="createassessmentofeducation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Assessment created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## updateAssessment

<a id="opIdupdateAssessment"></a>

`PATCH /assessment/{id}`

*Updates an assessment*

> Body parameter

```json
{
  "title": "string"
}
```

<h3 id="updateassessment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of assessment|
|body|body|[AssessmentProperties](#schemaassessmentproperties)|true|Updated assessment|

<h3 id="updateassessment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Assessment updated|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Assessment not found|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="bildungsportal-graduation">graduation</h1>

Access to Graduations

## allGraduationsOfMatriculation

<a id="opIdallGraduationsOfMatriculation"></a>

`GET /matriculation/{id}/graduation`

*Returns all graduation of specific matriculation*

<h3 id="allgraduationsofmatriculation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of matriculation|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "matriculationId": 0,
    "date": "string"
  }
]
```

<h3 id="allgraduationsofmatriculation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="allgraduationsofmatriculation-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[GraduationProperties](#schemagraduationproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» matriculationId|integer(int64)|false|none|none|
|»» date|string(iso8601)|true|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createGraduationOfMatriculation

<a id="opIdcreateGraduationOfMatriculation"></a>

`POST /matriculation/{id}/graduation`

*Creates a new graduation for specific matriculation*

> Body parameter

```json
{
  "matriculationId": 0,
  "date": "string"
}
```

<h3 id="creategraduationofmatriculation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of matriculation|
|body|body|[Graduation](#schemagraduation)|true|New graduation to be created|

<h3 id="creategraduationofmatriculation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Graduation created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## updateGraduation

<a id="opIdupdateGraduation"></a>

`PATCH /graduation/{id}`

*Updates an graduation*

> Body parameter

```json
{
  "matriculationId": 0,
  "date": "string"
}
```

<h3 id="updategraduation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of graduation|
|body|body|[GraduationProperties](#schemagraduationproperties)|true|Updated graduation|

<h3 id="updategraduation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Graduation updated|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Graduation not found|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="bildungsportal-grade">grade</h1>

Access to Grades

## allGradesOfMatriculation

<a id="opIdallGradesOfMatriculation"></a>

`GET /matriculation/{id}/grade`

*Returns all grade of specific matriculation*

<h3 id="allgradesofmatriculation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of matriculation|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "matriculationId": 0,
    "grade": 0,
    "date": "string"
  }
]
```

<h3 id="allgradesofmatriculation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="allgradesofmatriculation-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[GradeProperties](#schemagradeproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» matriculationId|integer(int64)|false|none|none|
|»» grade|number(float)|true|none|none|
|»» date|string(iso8601)|true|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createGradeOfMatriculation

<a id="opIdcreateGradeOfMatriculation"></a>

`POST /matriculation/{id}/grade`

*Creates a new grade for specific matriculation*

> Body parameter

```json
{
  "matriculationId": 0,
  "grade": 0,
  "date": "string"
}
```

<h3 id="creategradeofmatriculation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of matriculation|
|body|body|[Grade](#schemagrade)|true|New grade to be created|

<h3 id="creategradeofmatriculation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Grade created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## updateGrade

<a id="opIdupdateGrade"></a>

`PATCH /grade/{id}`

*Updates an grade*

> Body parameter

```json
{
  "matriculationId": 0,
  "grade": 0,
  "date": "string"
}
```

<h3 id="updategrade-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of grade|
|body|body|[GradeProperties](#schemagradeproperties)|true|Updated grade|

<h3 id="updategrade-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Grade updated|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Grade not found|None|

<aside class="success">
This operation does not require authentication
</aside>

## allGradesOfAssessment

<a id="opIdallGradesOfAssessment"></a>

`GET /assessment/{id}/grade`

*Returns all grade of specific assessment*

<h3 id="allgradesofassessment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of assessment|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "matriculationId": 0,
    "grade": 0,
    "date": "string"
  }
]
```

<h3 id="allgradesofassessment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Successful operation|Inline|

<h3 id="allgradesofassessment-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[allOf]|false|none|none|

*allOf*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|[GradeProperties](#schemagradeproperties)|false|none|none|
|»» id|integer(int64)|false|read-only|none|
|»» matriculationId|integer(int64)|false|none|none|
|»» grade|number(float)|true|none|none|
|»» date|string(iso8601)|true|none|none|

*and*

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» *anonymous*|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## createGradeOfAssessment

<a id="opIdcreateGradeOfAssessment"></a>

`POST /assessment/{id}/grade`

*Creates a new grade for specific assessment*

> Body parameter

```json
{
  "matriculationId": 0,
  "grade": 0,
  "date": "string"
}
```

<h3 id="creategradeofassessment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of assessment|
|body|body|[Grade](#schemagrade)|true|New grade to be created|

<h3 id="creategradeofassessment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Grade created|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="bildungsportal-requirement">requirement</h1>

Access to Requirements

## addQualificationsOfEducation

<a id="opIdaddQualificationsOfEducation"></a>

`POST /education/{id}/qualification`

*Adds a possible qualification for specific education*

> Body parameter

```json
[
  0
]
```

<h3 id="addqualificationsofeducation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of education|
|body|body|array[integer]|true|List of qualification ids|

<h3 id="addqualificationsofeducation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Qualification added|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## removeQualificationsOfEducation

<a id="opIdremoveQualificationsOfEducation"></a>

`DELETE /education/{educationId}/qualification/{qualificationId}`

*Removes a possible qualifications for specific education*

<h3 id="removequalificationsofeducation-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|educationId|path|integer|true|Id of education|
|qualificationId|path|integer|true|Id of qualification|

<h3 id="removequalificationsofeducation-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Qualification removed|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Requirement does not exist|None|

<aside class="success">
This operation does not require authentication
</aside>

## allEducationsOfQualification

<a id="opIdallEducationsOfQualification"></a>

`GET /qualification/{id}/education`

*Returns all possible educations of specific qualification*

<h3 id="alleducationsofqualification-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of qualification|

> Example responses

> 200 Response

```json
[
  0
]
```

<h3 id="alleducationsofqualification-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|List of education ids|Inline|

<h3 id="alleducationsofqualification-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## addEducationsOfQualification

<a id="opIdaddEducationsOfQualification"></a>

`POST /qualification/{id}/education`

*Adds a possible education for specific qualification*

> Body parameter

```json
[
  0
]
```

<h3 id="addeducationsofqualification-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer|true|Id of qualification|
|body|body|array[integer]|true|List of education ids|

<h3 id="addeducationsofqualification-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Education added|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Request is incomplete or invalid|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|User is not authorized|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Insufficient permissions|None|

<aside class="success">
This operation does not require authentication
</aside>

## removeEducationsOfQualification

<a id="opIdremoveEducationsOfQualification"></a>

`DELETE /qualification/{qualificationId}/education/{educationId}`

*Removes a possible educations for specific qualification*

<h3 id="removeeducationsofqualification-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|qualificationId|path|integer|true|Id of qualification|
|educationId|path|integer|true|Id of education|

<h3 id="removeeducationsofqualification-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Education removed|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Requirement does not exist|None|

<aside class="success">
This operation does not require authentication
</aside>

# Schemas

<h2 id="tocS_InstitutionProperties">InstitutionProperties</h2>
<!-- backwards compatibility -->
<a id="schemainstitutionproperties"></a>
<a id="schema_InstitutionProperties"></a>
<a id="tocSinstitutionproperties"></a>
<a id="tocsinstitutionproperties"></a>

```json
{
  "id": 0,
  "name": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|read-only|none|
|name|string(string)|false|none|none|

<h2 id="tocS_Institution">Institution</h2>
<!-- backwards compatibility -->
<a id="schemainstitution"></a>
<a id="schema_Institution"></a>
<a id="tocSinstitution"></a>
<a id="tocsinstitution"></a>

```json
{
  "id": 0,
  "name": "string"
}

```

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[InstitutionProperties](#schemainstitutionproperties)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|

<h2 id="tocS_LocationProperties">LocationProperties</h2>
<!-- backwards compatibility -->
<a id="schemalocationproperties"></a>
<a id="schema_LocationProperties"></a>
<a id="tocSlocationproperties"></a>
<a id="tocslocationproperties"></a>

```json
{
  "id": 0,
  "address": "string",
  "zip": "string",
  "city": "string",
  "institutionId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|read-only|none|
|address|string(string)|false|none|none|
|zip|string(string)|false|none|none|
|city|string(string)|false|none|none|
|institutionId|integer(int64)|false|none|none|

<h2 id="tocS_Location">Location</h2>
<!-- backwards compatibility -->
<a id="schemalocation"></a>
<a id="schema_Location"></a>
<a id="tocSlocation"></a>
<a id="tocslocation"></a>

```json
{
  "id": 0,
  "address": "string",
  "zip": "string",
  "city": "string",
  "institutionId": 0
}

```

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[LocationProperties](#schemalocationproperties)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|

<h2 id="tocS_StudentProperties">StudentProperties</h2>
<!-- backwards compatibility -->
<a id="schemastudentproperties"></a>
<a id="schema_StudentProperties"></a>
<a id="tocSstudentproperties"></a>
<a id="tocsstudentproperties"></a>

```json
{
  "id": 0,
  "name": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|read-only|none|
|name|string(string)|false|none|none|

<h2 id="tocS_Student">Student</h2>
<!-- backwards compatibility -->
<a id="schemastudent"></a>
<a id="schema_Student"></a>
<a id="tocSstudent"></a>
<a id="tocsstudent"></a>

```json
{
  "id": 0,
  "name": "string"
}

```

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[StudentProperties](#schemastudentproperties)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|

<h2 id="tocS_EducationProperties">EducationProperties</h2>
<!-- backwards compatibility -->
<a id="schemaeducationproperties"></a>
<a id="schema_EducationProperties"></a>
<a id="tocSeducationproperties"></a>
<a id="tocseducationproperties"></a>

```json
{
  "id": 0,
  "locationId": 0,
  "title": "string",
  "description": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|read-only|none|
|locationId|integer(int64)|false|none|none|
|title|string(string)|false|none|none|
|description|string(string)|false|none|none|

<h2 id="tocS_Education">Education</h2>
<!-- backwards compatibility -->
<a id="schemaeducation"></a>
<a id="schema_Education"></a>
<a id="tocSeducation"></a>
<a id="tocseducation"></a>

```json
{
  "id": 0,
  "locationId": 0,
  "title": "string",
  "description": "string"
}

```

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[EducationProperties](#schemaeducationproperties)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|

<h2 id="tocS_QualificationProperties">QualificationProperties</h2>
<!-- backwards compatibility -->
<a id="schemaqualificationproperties"></a>
<a id="schema_QualificationProperties"></a>
<a id="tocSqualificationproperties"></a>
<a id="tocsqualificationproperties"></a>

```json
{
  "id": 0,
  "name": "string",
  "description": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|read-only|none|
|name|string(string)|false|none|none|
|description|string(string)|false|none|none|

<h2 id="tocS_Qualification">Qualification</h2>
<!-- backwards compatibility -->
<a id="schemaqualification"></a>
<a id="schema_Qualification"></a>
<a id="tocSqualification"></a>
<a id="tocsqualification"></a>

```json
{
  "id": 0,
  "name": "string",
  "description": "string"
}

```

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[QualificationProperties](#schemaqualificationproperties)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|

<h2 id="tocS_MatriculationProperties">MatriculationProperties</h2>
<!-- backwards compatibility -->
<a id="schemamatriculationproperties"></a>
<a id="schema_MatriculationProperties"></a>
<a id="tocSmatriculationproperties"></a>
<a id="tocsmatriculationproperties"></a>

```json
{
  "id": 0,
  "studentId": 0,
  "educationId": 0,
  "date": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|read-only|none|
|studentId|integer(int64)|false|none|none|
|educationId|integer(int64)|false|none|none|
|date|string(iso8601)|false|none|none|

<h2 id="tocS_Matriculation">Matriculation</h2>
<!-- backwards compatibility -->
<a id="schemamatriculation"></a>
<a id="schema_Matriculation"></a>
<a id="tocSmatriculation"></a>
<a id="tocsmatriculation"></a>

```json
{
  "id": 0,
  "studentId": 0,
  "educationId": 0,
  "date": "string"
}

```

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[MatriculationProperties](#schemamatriculationproperties)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|

<h2 id="tocS_AssessmentProperties">AssessmentProperties</h2>
<!-- backwards compatibility -->
<a id="schemaassessmentproperties"></a>
<a id="schema_AssessmentProperties"></a>
<a id="tocSassessmentproperties"></a>
<a id="tocsassessmentproperties"></a>

```json
{
  "id": 0,
  "title": "string",
  "educationId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|read-only|none|
|title|string(string)|false|none|none|
|educationId|integer(int64)|false|read-only|none|

<h2 id="tocS_Assessment">Assessment</h2>
<!-- backwards compatibility -->
<a id="schemaassessment"></a>
<a id="schema_Assessment"></a>
<a id="tocSassessment"></a>
<a id="tocsassessment"></a>

```json
{
  "id": 0,
  "title": "string",
  "educationId": 0
}

```

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[AssessmentProperties](#schemaassessmentproperties)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|

<h2 id="tocS_GraduationProperties">GraduationProperties</h2>
<!-- backwards compatibility -->
<a id="schemagraduationproperties"></a>
<a id="schema_GraduationProperties"></a>
<a id="tocSgraduationproperties"></a>
<a id="tocsgraduationproperties"></a>

```json
{
  "id": 0,
  "matriculationId": 0,
  "date": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|read-only|none|
|matriculationId|integer(int64)|false|none|none|
|date|string(iso8601)|true|none|none|

<h2 id="tocS_Graduation">Graduation</h2>
<!-- backwards compatibility -->
<a id="schemagraduation"></a>
<a id="schema_Graduation"></a>
<a id="tocSgraduation"></a>
<a id="tocsgraduation"></a>

```json
{
  "id": 0,
  "matriculationId": 0,
  "date": "string"
}

```

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[GraduationProperties](#schemagraduationproperties)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|

<h2 id="tocS_GradeProperties">GradeProperties</h2>
<!-- backwards compatibility -->
<a id="schemagradeproperties"></a>
<a id="schema_GradeProperties"></a>
<a id="tocSgradeproperties"></a>
<a id="tocsgradeproperties"></a>

```json
{
  "id": 0,
  "matriculationId": 0,
  "grade": 0,
  "date": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|read-only|none|
|matriculationId|integer(int64)|false|none|none|
|grade|number(float)|true|none|none|
|date|string(iso8601)|true|none|none|

<h2 id="tocS_Grade">Grade</h2>
<!-- backwards compatibility -->
<a id="schemagrade"></a>
<a id="schema_Grade"></a>
<a id="tocSgrade"></a>
<a id="tocsgrade"></a>

```json
{
  "id": 0,
  "matriculationId": 0,
  "grade": 0,
  "date": "string"
}

```

### Properties

allOf

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[GradeProperties](#schemagradeproperties)|false|none|none|

and

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|object|false|none|none|

