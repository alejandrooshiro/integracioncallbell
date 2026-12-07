# Tanda de pruebas — Integración Callbell → HubSpot

Proyecto: Tarjeta Celeste
Workflows: `TC | Batch Nocturno Callbell → HubSpot` (padre) + `TC | SUB | Procesar 1 Contacto` (sub)

---

## Cómo usar este documento

Los casos están agrupados en 4 tandas de ejecución. Cada tanda tiene un
nivel distinto de riesgo, requisitos previos y esfuerzo. Ejecutar en
orden: Tanda 1 → 2 → 3 → 4.

Cada caso tiene:
- **Input** que hay que armar (mock o real).
- **Comportamiento esperado** paso a paso.
- **Criterio pasa/no-pasa** con ✅ (esperado) y ❌ (falla grave).

---

## Las 3 dimensiones de los casos

Los casos combinan 3 dimensiones independientes:

**A — Estado del contacto en HubSpot** (qué encuentra el Search):
- A1: no existe (match 0)
- A2: existe con email
- A3: existe con phone o mobilephone (sin email o email distinto)

**B — Estado del deal en HubSpot** (qué encuentra GET Deal Associations):
- B1: sin deals
- B2: con deal abierto (Prospecto / En Avance / Seguimiento / Oportunidad)
- B3: solo con deals terminales (Ganada / Perdida / Caído)
- B4: con varios deals (algunos abiertos, algunos terminales)

**C — Estado del transcript en Callbell** (qué trae GET Messages):
- C1: 0 mensajes
- C2: pocos mensajes (<10, cabe entero)
- C3: muchos mensajes (>>60k chars, se trunca)
- C4: con adjuntos (imágenes, audios, docs)
- C5: solo notas del sistema (asignaciones, conversation closed)

---

## TANDA 1 — Sub aislado con Pin Data (mock)

**Objetivo**: validar las ramas principales del código sin tocar datos reales.
**Prerrequisito**: ninguno. Ejecutable de inmediato.
**Duración estimada**: ~1hr.

**Regla de los mocks del sub**: el sub recibe los datos ya normalizados por el padre. Por eso `canal` debe ser el **valor interno** del desplegable de HubSpot (`ecommerce`, `form_quote`, `form_contact`, `Whatsapp`, `PautaWapp`, `Referido`, `Cliente`, `Email`, `Teléfono`, `Otro`), no la etiqueta que se ve en Callbell. Un valor que no coincida hace que `POST Deal` / `PATCH Deal` fallen con 400 `INVALID_OPTION`. La traducción etiqueta → interno vive en `Normalize Contacts` del padre (Caso 23).

---

### Caso 1: Contacto nuevo + Deal nuevo (camino "crear todo")

**Dimensiones**: A1 + B1 + C2

**Input mock** (Pin Data en `Trigger (from Padre)` del sub):
```json
[{
  "uuid": "test-fake-uuid-001",
  "name": "Test Uno",
  "phoneRaw": "+5490000000001",
  "phoneNormalized": "5490000000001",
  "conversationHref": "https://dash.callbell.eu/chat/fake001",
  "funnelStage": "Prospecto",
  "correo_de_contacto": "testuno@example.com",
  "destino": "Chile",
  "canal": "Whatsapp",
  "plan": "Celeste 12K",
  "salida": 1803859200000,
  "regreso": 1804723200000,
  "dias": 10,
  "cantidad_pasajeros": 2,
  "assignedUser": "",
  "funnelId": null,
  "isTerminal": false
}]
```

**Notas sobre el mock**:
- Email: `testuno@nowhere.local` (versión anterior) es rechazado por HubSpot con `INVALID_EMAIL` porque el TLD `.local` no valida. Se usa `example.com`.
- Fechas: `salida=1803859200000` (01/03/2027 UTC) y `regreso=1804723200000` (11/03/2027 UTC), en el futuro. Con fechas pasadas, la automatización de HubSpot del cliente ("prospectos con salida vencida → Prospecto Caído") mueve el deal antes de que se pueda verificar la etapa asignada por el sub.
- Plan: se usa `Celeste 12K`, un valor real del desplegable. Un valor que no exista entre las opciones puede hacer que HubSpot rechace el deal con 400 (no verificado: siempre usamos un valor válido), así que los mocks no deben inventar planes.

**Comportamiento esperado**:
- `Search HS Contact` → `total: 0`
- `Pick Match` → `needsCreation: true`
- `Create HS Contact` → 201, devuelve ID nuevo
- `GET Deal Associations` → `results: []`
- `Pick Deal` → `hasOpenDeal: false`
- `POST Deal (new)` → 201, devuelve ID nuevo
- Falla en `GET Callbell Messages` porque el UUID es falso (esperado)

**Criterio pasa/no-pasa**:
- ✅ El sub falla en `GET Callbell Messages` (no en los anteriores).
- ✅ En HubSpot aparece un contacto NUEVO con `firstname: "Test"`, `lastname: "Uno"` (el split por espacio de `Pick Match` separa el nombre), email y phone poblados.
- ✅ El contacto queda asociado a la empresa **Tarjeta Celeste Argentina** (ID `21873670426`, seteado en `Config.COMPANY_ID`). En el registro del contacto, sección Empresas debe mostrar (1).
- ✅ El contacto nuevo tiene la propiedad **Canal = Whatsapp** (propiedad de contacto `canal`, valor seteado en `Config.CONTACT_CANAL`).
- ✅ El deal nuevo tiene **País = Argentina** (propiedad `pais`, texto; valor en `Config.DEAL_PAIS`).
- ✅ El mock trae `assignedUser: ""`: `Resolve Owner` devuelve `ownerWarning: "sin_asignado"` y el deal se crea **sin propietario** (el propietario se prueba en el Caso 22).
- ✅ En HubSpot aparece un deal NUEVO con `dealname: "5490000000001"`, `dealstage: 117035307`, `destino: "Chile"`, `canal: "Whatsapp"`, `dias: 10`, `cantidad_pasajeros: 2`, `plan: "Celeste 12K"`, `correo_de_contacto: "testuno@example.com"`, `salida` y `regreso` con las fechas de marzo 2027.
- ✅ El deal está asociado al contacto (revisar en HubSpot que el contacto aparece en la sección "Contactos" del deal).
- ✅ **Sobrevivencia de etapa**: 2-3 minutos después de la ejecución, el deal sigue en Prospecto. Si cayó a Prospecto Caído por la automatización del cliente, revisar la regla y las fechas del mock — con salida futura NO debería activarse.
- ❌ Si el contacto se crea vacío, FALLA.
- ❌ Si el deal se crea sin properties (dealstage vacío, sin canal), FALLA.
- ❌ Si el contacto queda sin empresa asociada (Empresas (0)), FALLA.
- ❌ Si el contacto queda sin Canal o el deal sin País, FALLA.

**Limpieza post-test**: borrar el contacto y deal creados. Esperar ~1 min antes de re-ejecutar (delay del índice de búsqueda de HubSpot).

---

### Caso 3: Contacto existente + Sin deals (crear deal para contacto huérfano)

**Dimensiones**: A2 + B1 + C2

**Cómo conseguirlo**: en HubSpot, buscar un contacto que NO tenga deals asociados. Anotar su email o phone. Recomendado: crear a mano un contacto de prueba (ej. nombre `Test Huerfano`, phone `5490000000003`, email `testhuerfano@example.com`) para no tocar clientes reales, y **esperar ~1 minuto** antes de ejecutar: el índice de búsqueda de HubSpot tarda en ver contactos nuevos y, si el Search no lo encuentra, el sub crea un duplicado y el test falla por una razón falsa.

**Input mock**:
```json
[{
  "uuid": "test-fake-uuid-003",
  "name": "Nombre Real Del Contacto",
  "phoneRaw": "+PHONE_REAL",
  "phoneNormalized": "PHONE_REAL",
  "correo_de_contacto": "EMAIL_REAL",
  "funnelStage": "En Avance",
  "conversationHref": "https://dash.callbell.eu/chat/fake003",
  "destino": "Brasil",
  "canal": "ecommerce",
  "plan": "Celeste 12K",
  "salida": null, "regreso": null, "dias": null, "cantidad_pasajeros": null,
  "assignedUser": "",
  "funnelId": null,
  "isTerminal": false
}]
```

**Comportamiento esperado**:
- `Search HS Contact` → `total: 1` con el contacto real
- `Pick Match` → `needsCreation: false`, `hsAction: "found_by_email"` (o found_by_phone)
- `GET Deal Associations` → `results: []`
- `Pick Deal` → `hasOpenDeal: false`
- `POST Deal (new)` → crea deal nuevo asociado al contacto existente
- Falla en mensajes (UUID falso).

**Criterio pasa/no-pasa**:
- ✅ NO se crea un contacto nuevo (verificar buscando por email en HubSpot que sigue habiendo 1 solo).
- ✅ El deal nuevo queda asociado al contacto existente.
- ✅ `dealstage: 1418703761` (En Avance).
- ✅ El deal nuevo tiene `pais: "Argentina"` y Canal = Ecommerce (valor interno `ecommerce`; con la etiqueta `Ecommerce` HubSpot responde 400 `INVALID_OPTION`, hallazgo de la primera corrida).
- ✅ El contacto existente NO se modifica (no se le pisa el Canal). Sí queda asociado a Tarjeta Celeste Argentina (`PUT Contact Company`); si ya tenía otra empresa primaria, verificar cómo quedó la asociación.
- ❌ Si crea contacto duplicado, FALLA.

**Limpieza**: borrar solo el deal nuevo, dejar el contacto.

---

### Caso 5: Contacto existente + Deal terminal (Ganada/Perdida/Caído)

**Dimensiones**: A2 + B3 + C2

**Cómo conseguirlo**: buscar en HubSpot un contacto cuyo único deal esté en "Oportunidad Ganada" o "Oportunidad Perdida".

**Input mock**: similar al Caso 3 pero con `funnelStage: "Prospecto"` (el operador de Callbell empezó un ciclo nuevo).

**Comportamiento esperado**:
- `Search` encuentra el contacto.
- `GET Deal Associations` → devuelve el deal terminal.
- `Pick Deal` → `hasOpenDeal: false` (porque el terminal se filtra).
- `POST Deal (new)` → crea un **segundo** deal en Prospecto.

**Criterio pasa/no-pasa**:
- ✅ El deal terminal viejo queda **intacto** (no se modifica).
- ✅ Se crea un deal nuevo separado, asociado al mismo contacto, con `pais: "Argentina"`.
- ✅ En HubSpot el contacto ahora tiene 2 deals: uno cerrado, uno nuevo abierto.
- ❌ Si actualiza el deal cerrado, FALLA GRAVE.

**Importancia**: es el flujo "cliente que compró en el pasado y vuelve a cotizar" — común en asistencia al viajero.

---

### Caso 6: Contacto sin respuesta (mandó 1 mensaje, nadie respondió)

**Dimensiones**: A2 + B2 + C2 (sin agente)

**Cómo conseguirlo**: en Callbell, buscar un contacto que haya mandado un solo mensaje y esté sin responder.

**Input mock**: datos reales del contacto + UUID real de Callbell.

**Comportamiento esperado**:
- `GET Messages` → trae 1 mensaje (el del cliente) + posiblemente eventos del sistema.
- `Format Transcript` → la heurística de `clientPhone` cae en el fallback (`m.status === 'sent'` no matchea nada, entonces `clientPhone = m.from` del primer mensaje real).
- La nota se crea con el nombre real del contacto en el único mensaje.

**Criterio pasa/no-pasa**:
- ✅ El transcript se sube con el mensaje del cliente correctamente atribuido a él (no como "Agente").
- ✅ `totalMensajes >= 1`.
- ❌ Si el mensaje aparece como "Agente:", FALLA (bug de detección de clientPhone).

**Importancia crítica**: es el escenario principal de pruebas mencionado por el cliente.

---

### Caso 11: Contacto sin phone Y sin email

**Dimensiones**: sin identificador

**Input mock**:
```json
[{
  "uuid": "test-fake-uuid-011",
  "name": "Sin Identificador",
  "phoneRaw": "",
  "phoneNormalized": "",
  "correo_de_contacto": "",
  "conversationHref": "https://dash.callbell.eu/chat/fake011",
  "funnelStage": "Prospecto",
  "assignedUser": "",
  "funnelId": null,
  "isTerminal": false,
  "salida": null, "regreso": null, "dias": null, "cantidad_pasajeros": null,
  "destino": "", "canal": "", "plan": ""
}]
```

**Comportamiento esperado**:
- `IF Has Identifier` → sale por rama false.
- `Return Skipped` → devuelve `status: "skipped_no_identifier"`.
- El sub termina inmediatamente sin tocar HubSpot ni Callbell.

**Criterio pasa/no-pasa**:
- ✅ `status: "skipped_no_identifier"` en el output final.
- ✅ NO se crea contacto ni deal en HubSpot.
- ✅ NO se toca el tag en Callbell (el tag debe permanecer para reintento manual).
- ❌ Si el sub sigue adelante e intenta cosas, FALLA.

---

### Caso 12: Custom fields vacíos

**Dimensiones**: A2 + B2 + C2 (con propiedades vacías en el input)

**Input mock**: el mock original de Pili con todos los custom fields en null/vacío excepto identificador.

**Alternativa recomendada (sin tocar a Pili)**: reusar el contacto de prueba `Test Huerfano` tras el Caso 5. Tiene un deal cerrado (Oportunidad Perdida) y uno abierto en Prospecto con Destino Peru, Canal Referido y Plan Celeste 12K, así que además cubre la dimensión B4 (varios deals, algunos abiertos y otros terminales). Mock:
```json
[{
  "uuid": "test-fake-uuid-012",
  "name": "Test Huerfano",
  "phoneRaw": "+5490000000003",
  "phoneNormalized": "5490000000003",
  "correo_de_contacto": "testhuerfano@example.com",
  "funnelStage": "En Avance",
  "conversationHref": "https://dash.callbell.eu/chat/fake012",
  "destino": "", "canal": "", "plan": "",
  "salida": null, "regreso": null, "dias": null, "cantidad_pasajeros": null,
  "assignedUser": "",
  "funnelId": null,
  "isTerminal": false
}]
```
Se cambia `funnelStage` a "En Avance" para que la actualización de un campo que sí viene sea visible. Esperado: el PATCH va al deal abierto (no al cerrado), la etapa pasa a En Avance, y Destino, Canal, Plan y País no cambian.

**Comportamiento esperado**:
- Todo el flujo corre normal.
- `Pick Deal` arma un `dealProps` mínimo: solo `dealstage`, `pipeline`, y `correo_de_contacto` si el matcheo fue por email.
- El PATCH Deal no incluye destino, canal, plan, fechas, etc.

**Criterio pasa/no-pasa**:
- ✅ El deal en HubSpot **mantiene sus valores previos** de los campos que no se pushearon (no se sobrescriben con vacío/null).
- ✅ Los campos que sí venían (email) se actualizan.
- ✅ `pais` y el propietario del deal NO se tocan en el PATCH (solo se setean al crear el deal).
- ❌ Si HubSpot sobrescribe destino con `null` o vacío, FALLA.

**Objetivo**: valida el behavior defensivo del `Pick Deal or Mark Create`.

---

### Caso 15: Contacto con `cant viajeros: 0`

**Dimensiones**: dato "malo" pero técnicamente válido

**Input mock**: mock de Pili con `cantidad_pasajeros: 0`.

**Comportamiento esperado**:
- El código actual: `if (contact.cantidad_pasajeros != null) dealProps.cantidad_pasajeros = contact.cantidad_pasajeros;`
- 0 no es null → sí se pushea 0 a HubSpot.

**Estado**: PENDIENTE DE DECISIÓN DEL CLIENTE.
- Si el cliente dice "0 es basura, no pushear" → modificar el código a `if (contact.cantidad_pasajeros != null && contact.cantidad_pasajeros > 0)`.
- Si el cliente dice "0 es válido" → dejarlo así.

**Acción**: no bloqueante para el resto de la tanda.

---

### Caso 21: Email con formato inválido (validación pre-HubSpot)

**Dimensiones**: A1/A2 + validación local de email

**Contexto**: HubSpot rechaza emails con formato inválido devolviendo 400 `INVALID_EMAIL`. Si el email inválido llega a `Create HS Contact`, el POST falla completo y el contacto no se crea. Para que un typo del operador en Callbell no rompa el sync entero del contacto, el sub valida el email en el nodo `Validate Email` (agregado post-Tanda 1). Los emails inválidos NO viajan al contacto de HubSpot pero SÍ al deal en `correo_de_contacto` (propiedad string, tolerante).

#### Caso 21a: phone válido + email inválido (contacto nuevo)

**Input mock**:
```json
[{
  "uuid": "test-fake-uuid-021a",
  "name": "Test Dos",
  "phoneRaw": "+5490000000002",
  "phoneNormalized": "5490000000002",
  "conversationHref": "https://dash.callbell.eu/chat/fake021a",
  "funnelStage": "Prospecto",
  "correo_de_contacto": "testdos@gmailcom",
  "destino": "Brasil",
  "canal": "Whatsapp",
  "plan": "Celeste 12K",
  "salida": null, "regreso": null, "dias": null, "cantidad_pasajeros": null,
  "assignedUser": "",
  "funnelId": null,
  "isTerminal": false
}]
```

**Comportamiento esperado**:
- `Validate Email` → `emailValid: false`, `emailForContact: ""`, `emailDescartado: "testdos@gmailcom"`.
- `IF Has Identifier` → sale por rama true (por el phone).
- `Build HS Search Body` → 2 `filterGroups` (phone y mobilephone). NO incluye email.
- `Search HS Contact` → `total: 0`.
- `Pick Match` → `needsCreation: true`, `createProps` con `firstname`, `lastname`, `phone`. NO tiene `email`.
- `Create HS Contact` → 201 (el 400 anterior se evita).
- `PUT Contact Company` → contacto asociado a empresa.
- Deal creado con `correo_de_contacto: "testdos@gmailcom"` (email crudo, tolerante).
- Sub falla en `GET Callbell Messages` (UUID falso).

**Criterio pasa/no-pasa**:
- ✅ Contacto creado con phone `5490000000002`, sin email.
- ✅ Contacto asociado a Tarjeta Celeste Argentina y con Canal = Whatsapp.
- ✅ Deal creado con `correo_de_contacto` = el string crudo del mock y `pais: "Argentina"`.
- ❌ Si `Create HS Contact` tira 400 `INVALID_EMAIL`, la validación no está funcionando.

**Limpieza**: borrar deal y contacto.

#### Caso 21b: sin phone + email inválido (sin identificador válido)

**Input mock**: como 21a pero con `phoneRaw: ""`, `phoneNormalized: ""`, `uuid: "test-fake-uuid-021b"`, `correo_de_contacto: "testtres@gmailcom"`.

**Comportamiento esperado**:
- `Validate Email` → `emailValid: false`, `emailDescartado: "testtres@gmailcom"`.
- `IF Has Identifier` → sale por rama false (ni phone válido ni email válido).
- `Return Skipped` → `status: "skipped_no_identifier"`, `emailDescartado: "testtres@gmailcom"`.
- NO se ejecuta el Search, NO se toca HubSpot ni Callbell.

**Criterio pasa/no-pasa**:
- ✅ `status: "skipped_no_identifier"` en el output final.
- ✅ `emailDescartado` poblado con el email inválido.
- ✅ NO se creó contacto ni deal en HubSpot.
- ❌ Si el sub sigue adelante e intenta el Search, la lógica del IF está mal.

**Limpieza**: ninguna (no toca HubSpot).

---

### Caso 22: Propietario del deal (desde `assignedUser` de Callbell)

**Dimensiones**: A1 + B1 + propietario

**Contexto**: al **crear** un deal, el sub asigna `hubspot_owner_id` buscando en HubSpot el propietario cuyo email coincide con `assignedUser` (email del operador asignado en Callbell, ej. `facundo.besana@tarjetaceleste.com`). Se consulta `GET /crm/v3/owners` (requiere el scope `crm.objects.owners.read`) y se matchea por email sin distinguir mayúsculas. Si no se puede resolver, el deal se crea igual sin propietario y el motivo queda en `ownerWarning` (visible en `Return OK` y en el Summary Log del padre). Los deals que se actualizan por PATCH no cambian de propietario.

**Atención con las pruebas**: usar el email de TU propio usuario de HubSpot, no el de un operador. HubSpot puede notificar al propietario de un deal nuevo y no conviene mandar avisos de prueba a operadores reales.

**Base del mock** (Pin Data; cambiar phone, uuid y `assignedUser` según el caso):
```json
[{
  "uuid": "test-fake-uuid-022",
  "name": "Test Cinco",
  "phoneRaw": "+5490000000004",
  "phoneNormalized": "5490000000004",
  "conversationHref": "https://dash.callbell.eu/chat/fake022",
  "funnelStage": "Prospecto",
  "correo_de_contacto": "testcinco@example.com",
  "destino": "Chile",
  "canal": "Whatsapp",
  "plan": "Celeste 12K",
  "salida": null, "regreso": null, "dias": null, "cantidad_pasajeros": null,
  "assignedUser": "TU_EMAIL_DE_USUARIO_HUBSPOT",
  "funnelId": null,
  "isTerminal": false
}]
```

#### Caso 22a: `assignedUser` = email de un usuario de HubSpot (requiere el scope `crm.objects.owners.read`)
- **Esperado**: `GET HS Owners` devuelve la lista con `results`; `Resolve Owner` → `ownerId` = ID de ese usuario, `ownerWarning: ""`, `dealPropsNew.hubspot_owner_id` poblado.
- ✅ El deal queda con **Propietario del negocio = ese usuario** y `pais: "Argentina"`.
- ✅ El match no distingue mayúsculas (probar también con el email en mayúsculas).
- Pre-flight: phone `5490000000004` sin contactos ni deals. Limpieza: borrar deal y contacto.

#### Caso 22b: `assignedUser` vacío
- **Esperado**: `Resolve Owner` → `ownerWarning: "sin_asignado"`, sin `hubspot_owner_id`.
- ✅ El deal se crea sin propietario y con `pais: "Argentina"`. ✅ El sync NO falla por esto.

#### Caso 22c: `assignedUser` con un email que no existe en HubSpot (`noexiste@tarjetaceleste.com`)
- **Esperado**: `ownerWarning: "no_encontrado: noexiste@tarjetaceleste.com"`.
- ✅ El deal se crea sin propietario. ✅ El sync NO falla.

#### Caso 22d: key de HubSpot SIN el scope `crm.objects.owners.read` (situación actual hasta ampliar permisos)
- **Esperado**: `GET HS Owners` falla con 403 `MISSING_SCOPES`, pero el nodo está en "continuar con la salida normal" y `Resolve Owner` devuelve `ownerWarning: "error_lookup: <email>"`.
- ✅ El deal se crea igual (sin propietario) con `pais: "Argentina"`. ❌ Si el sub se corta en `GET HS Owners`, FALLA (el propietario nunca debe impedir crear el deal).

**Nota**: en 22a–22c el sub sigue fallando en `GET Callbell Messages` (UUID falso), como en el resto de la Tanda 1.

---

## Registro de resultados — Tanda 1 (28/09/2026)

| Caso | Resultado | Nota |
|---|---|---|
| 1 | ✅ Pasa | Empresa Principal, Canal, País, sin propietario (`sin_asignado`), etapa estable con fechas futuras |
| 11 | ✅ Pasa | Skip por falta de identificador, `emailDescartado` vacío |
| 21a | ✅ Pasa | Contacto creado sin email, deal con `correo_de_contacto` crudo |
| 21b | ✅ Pasa | `skipped_no_identifier` con `emailDescartado` |
| 22a | ✅ Pasa | Propietario asignado por email de `assignedUser` |
| 22b | ✅ Pasa | Cubierto por el Caso 1 (`assignedUser` vacío) |
| 22c | ✅ Pasa | `no_encontrado`, deal creado sin propietario |
| 22d | ⏳ Opcional | Simular con Pin Data en `GET HS Owners`; con la key actual no se puede provocar un 403 real |
| 3 | ✅ Pasa | 1ª corrida: `POST Deal` 400 `INVALID_OPTION` por canal `Ecommerce` (el interno es `ecommerce`); corregido en el padre (Caso 23). 2ª corrida con `canal: "ecommerce"`: contacto existente encontrado por email (sin duplicados), deal nuevo en En Avance con País Argentina y Canal Ecommerce |
| 5 | ✅ Pasa | Contacto existente con deal en Oportunidad Perdida: el sub lo ignora (`hasOpenDeal: false`, sin `PATCH Deal`) y crea un deal nuevo en Prospecto; el contacto queda con 2 deals |
| (B2, sin número) | ✅ Pasa | Corrida accidental del Caso 3 con deal abierto: `PATCH Deal` actualizó Destino, Canal y etapa; País y propietario no cambiaron. La etapa retrocedió de En Avance a Prospecto (pregunta abierta 5) |
| 12 | ⏳ Pendiente | Reusar el contacto de prueba del Caso 5 (ver el caso) |
| 23 | ✅ Pasa | Mapeo de canal verificado en n8n: `ecommerce`, `form_quote`, `form_contact`; "Pauta" queda vacío y en `canalRawInvalido` |
| 6 | ⏳ Pendiente | Necesita UUID real de Callbell |

---

## Cambios aplicados al sub post-Tanda 1

Estos cambios se integraron al sub como resultado de hallazgos del Caso 1 y quedan como parte del baseline. Los tests anteriores deben re-ejecutarse contra esta versión.

**1. Asociación a empresa principal**
- Nuevo campo en `Config`: `COMPANY_ID = "21873670426"` (Tarjeta Celeste Argentina).
- Nuevo nodo HTTP `PUT Contact Company` entre `Consolidate ContactId` y `GET Deal Associations`. Hace PUT a `/crm/v4/objects/contacts/{id}/associations/companies/{COMPANY_ID}` con `associationTypeId: 1` (primaria). Cubre tanto contactos nuevos como existentes; es idempotente.
- `GET Deal Associations` ahora lee `hubspotContactId` de `Consolidate ContactId` (antes leía `$json`, que después del PUT queda contaminado con la respuesta del PUT).
- Nota: en contactos que ya tengan otra empresa primaria, HubSpot mantiene la primaria existente y crea la nueva asociación sin etiqueta. Validar en Casos 3, 5.

**2. Validación de email pre-HubSpot**
- Nuevo Code node `Validate Email` entre `Config` e `IF Has Identifier`.
- Regex: `/^[^\s@]+@[^\s@.]+(\.[^\s@.]+)*\.[^\s@.]{2,}$/`. Detecta typos de estructura (falta de punto, doble @, espacios, dos emails con coma). NO detecta TLD inexistentes tipo `.con` (limitación conocida — recuperable vía Summary Log).
- `IF Has Identifier` cond 2 ahora es `emailValid === true` (antes: `notEmpty`).
- `Build HS Search Body` lee el email validado (trimmed).
- `Pick Match or Mark Create` omite `email` de `createProps` si el email crudo no pasó validación.
- Emails inválidos igual llegan al deal vía `correo_de_contacto` (propiedad string).
- `Return Skipped` y `Return OK` propagan `emailDescartado` para el Summary Log.

**3. Summary Log del padre (opcional pero recomendado)**
- Se agregó reporting de `emailsDescartados` con el mismo patrón que `canalesInvalidos`. Un email inválido no rompe el sync pero queda visible en el log para que el cliente lo corrija en Callbell.

**4. País, Canal del contacto y propietario del deal**
- `Config`: nuevos campos `DEAL_PAIS = "Argentina"` y `CONTACT_CANAL = "Whatsapp"`.
- `Pick Match or Mark Create`: al **crear** un contacto se agrega `canal: "Whatsapp"` (propiedad de contacto `canal`, desplegable, valor interno `Whatsapp`). Los contactos existentes no se modifican.
- Rama de creación de deal (`IF Has Open Deal` = false): nuevos nodos `GET HS Owners` (HTTP, en "continuar con la salida normal" ante error) y `Resolve Owner` (Code) antes de `POST Deal (new)`. `Resolve Owner` arma las properties del deal nuevo: las de `Pick Deal` + `pais: "Argentina"` + `hubspot_owner_id` si el email de `assignedUser` matchea con un propietario de HubSpot.
- `POST Deal (new)` ahora lee `dealPropsNew` y `hubspotContactId` desde `Resolve Owner`.
- `Return OK` propaga `ownerId` y `ownerWarning`; el Summary Log del padre lista los "deals nuevos sin propietario" con el motivo (`sin_asignado`, `no_encontrado: <email>`, `error_lookup: <email>`).
- Solo aplica a deals **nuevos**: los deals que se actualizan por PATCH no cambian ni el país ni el propietario.
- Requisito de la key de HubSpot: scope `crm.objects.owners.read`. Sin él, el sync funciona igual pero los deals nuevos quedan sin propietario (Caso 22d). Si `PUT Contact Company` devolviera 403 `MISSING_SCOPES`, agregar también `crm.objects.companies.read`.

**5. Filtro defensivo de tag en `Normalize Contacts` (padre)**
- Hallazgo del 30/09/2026: la API de Callbell no devuelve vacío cuando el tag no matchea a nadie, devuelve todos los contactos de la cuenta. Sin este filtro, una noche sin contactos taggeados (fin de semana, feriado) procesaría toda la base de contactos como si fueran nuevos.
- `Normalize Contacts` ahora descarta cualquier contacto cuyo `tags` no incluya exactamente `Config.tag_sync`, sin confiar en el filtro de la API. El match es case-sensitive por diseño (coherente con que el tag se elige de un dropdown en Callbell, no se tipea).
- Si el filtro descarta a todos, cae en `_empty: true` igual que el camino de "0 contactos", sin tocar HubSpot.

**6. Canal: traducción etiqueta → valor interno (padre)**
- Detectado en el Caso 3. `Normalize Contacts` validaba el canal contra una lista de etiquetas y mandaba la etiqueta tal cual; para `Ecommerce`, `Formulario de cotización` y `Formulario de contacto` HubSpot devuelve 400 `INVALID_OPTION` porque espera `ecommerce`, `form_quote` y `form_contact`. Sin este arreglo, los deals de esos 3 canales habrían fallado en producción (en creación y en actualización).
- Ahora usa `CANAL_MAP` (etiqueta → valor interno). Las etiquetas desconocidas siguen quedando vacías y reportadas en `canalRawInvalido`.

**6. Automatizaciones de HubSpot del lado del cliente (no son cambios, es contexto)**
- Workflow de Canal: si el contacto tiene `canal`, completa en el deal `Teléfono de contacto` y `Descripción de la oferta` con el teléfono. Como el sub ahora manda `canal: "Whatsapp"` al crear contactos, se va a disparar en los deals nuevos. Observado en la Tanda 1: se completó en los 3 deals creados sin fechas (22a, 22c, 21a) y no en el del Caso 1, que traía fechas; causa sin confirmar.
- Workflow de fecha de salida: existe una automatización en HubSpot que mueve deals a "Prospecto Caído" cuando la fecha de salida está vencida (regla exacta pendiente de confirmar con el cliente). Los mocks de test que usen `salida` en el pasado van a caer a "Prospecto Caído" al minuto de creados. Usar fechas futuras en todos los mocks donde importe verificar la etapa asignada por el sub.

---

## TANDA 2 — Sub con contactos reales (casos de transcript)

**Objetivo**: validar que el manejo de transcripts reales funciona con adjuntos, longitud, y estructura variada.
**Prerrequisito**: identificar contactos reales en Callbell/HubSpot que cumplan las condiciones.
**Duración estimada**: ~1.5hr.

---

### Caso 4: Contacto existente por phone (sin email o email distinto)

**Dimensiones**: A3 + B2 + C2

**Cómo conseguirlo**: en HubSpot buscar un contacto que tenga phone pero email vacío o placeholder autogenerado que NO matchee con el email de Callbell.

**Input mock**: email vacío (`"correo_de_contacto": ""`), con phone real.

**Comportamiento esperado**:
- `Search` con solo phone en filterGroups.
- Match por `phone` (o por `mobilephone`).
- `hsAction: "found_by_phone"` (o `"found_by_mobilephone"`).

**Criterio pasa/no-pasa**:
- ✅ Encuentra el contacto sin usar email.
- ✅ Actualiza el deal existente.

---

### Caso 7: Conversación muy larga

**Dimensiones**: C3

**Cómo conseguirlo**: buscar en Callbell un contacto con conversación de meses, muchos mensajes.

**Comportamiento esperado**:
- `GET Messages` trae N páginas.
- `Format Transcript` acumula todos, pasa el límite de 60k chars.
- Se activa `truncado: true` con el banner de "mostrando últimos X de Y mensajes".

**Criterio pasa/no-pasa**:
- ✅ `truncado: true` en el output.
- ✅ La nota en HubSpot arranca con el banner "[ALERTA] Conversacion larga...".
- ✅ La nota incluye el link a Callbell para ver el resto.
- ✅ La nota no excede los ~60k chars.

---

### Caso 8: Con muchos adjuntos

**Dimensiones**: C4

**Cómo conseguirlo**: Pili ya sirve (tiene 2 imágenes). Para stress test, buscar contactos con audios o PDFs.

**Comportamiento esperado**:
- Las imágenes se renderizan como `<img>` en el HTML.
- Audios/docs/videos aparecen como links `<a>` con etiqueta de tipo.

**Criterio pasa/no-pasa**:
- ✅ En la nota de HubSpot, las imágenes se ven inline.
- ✅ Los otros adjuntos aparecen como links clickeables.
- ✅ Si el mensaje tenía caption igual al texto, no se duplica.

---

### Caso 9: Solo eventos del sistema

**Dimensiones**: C5

**Cómo conseguirlo**: raro pero existe. Contacto en Callbell que solo tiene eventos "Conversation was closed", "Conversation was assigned", sin mensajes reales.

**Comportamiento esperado**:
- `clientPhone` queda en null.
- El fallback tampoco encuentra nada.
- `Format Transcript` corre igual pero cada línea sale como ". Sistema: X".

**Criterio pasa/no-pasa**:
- ✅ La nota se crea sin errores.
- ✅ Todos los mensajes aparecen como "Sistema".
- ❌ Si tira null pointer, FALLA.

---

### Caso 14: Contacto sin funnelStage claro ("Sin etapa")

**Dimensiones**: funnelId nulo

**Cómo conseguirlo**: contacto en Callbell que nunca fue asignado a una etapa del funnel de ventas.

**Comportamiento esperado**:
- `Normalize Contacts` asigna `funnelStage: "Sin etapa"`.
- `Pick Deal` mapea a `dealstage: 117035307` (default Prospecto según el STAGE_MAP).

**Criterio pasa/no-pasa**:
- ✅ El deal se crea/actualiza en Prospecto.
- ✅ No hay error de "dealstage inválido".

---

## TANDA 3 — Padre en modo test

**Objetivo**: validar el orquestador, el loop, el continue-on-fail, y el Summary Log.
**Prerrequisito**: taggear contactos reales con `Integracion_Hubspot` en Callbell.
**Duración estimada**: ~1hr + coordinación.

---

### Caso 16: Batch con 0 contactos taggeados

**Hallazgo (30/09/2026)**: la API de Callbell, cuando el tag pedido no matchea a NINGÚN contacto, no devuelve una lista vacía — devuelve TODOS los contactos de la cuenta (confirmado con ~123 registros usando un tag inexistente). Esto pasaría cada noche sin contactos taggeados (fines de semana, feriados). El case-sensitive del tag es un factor menor porque el tag se elige desde un dropdown en Callbell (no se tipea a mano), así que un typo de un operador es poco probable; el riesgo real y garantizado es simplemente que una noche no haya NADIE taggeado.

**Mitigación aplicada**: `Normalize Contacts` ahora descarta explícitamente cualquier contacto cuyo array `tags` no incluya el string exacto de `Config.tag_sync`, sin confiar en que la API ya filtró. Si tras ese filtro no queda ningún contacto, cae en `_empty: true` igual que antes.

**Setup**: correr el padre cuando no hay ningún contacto con tag `Integracion_Hubspot`.

**Comportamiento esperado**:
- `Normalize Contacts` devuelve `{_empty: true}`.
- `IF Empty` sale por rama true.
- Termina en `Empty End` con mensaje "Sin contactos con tag para procesar".

**Criterio pasa/no-pasa**:
- ✅ El padre termina sin errores.
- ✅ No se ejecuta el loop.
- ✅ No hay side effects en HubSpot ni Callbell.
- ✅ Si al ejecutar `GET Callbell Contacts` la API devuelve contactos (aunque sea de otros tags, como pasó en la prueba real), `Normalize Contacts` los descarta a todos igual y cae en `_empty: true`. Verificar viendo el output de `Normalize Contacts` directamente, no solo el resultado final.

---

### Caso 17: Batch con 1 contacto OK

**Setup**: taggear solo Pili con `Integracion_Hubspot` en Callbell.

**Comportamiento esperado**:
- Ejecución completa del sub una vez.
- `Summary Log` con `total: 1, ok: 1, errors: 0, skipped_no_identifier: 0`.
- El tag desaparece de Pili en Callbell después.

**Criterio pasa/no-pasa**:
- ✅ Todos los outputs coinciden con la ejecución individual del sub que ya se hizo.
- ✅ El tag se remueve efectivamente.
- ✅ Si Pili tiene canal viejo ("Pauta"), aparece en Summary Log en la sección "WARNING: canales invalidos".

---

### Caso 18: Batch con N contactos, todos OK (N=3-5)

**Setup**: taggear Pili, Guillermo, Laura, + 1-2 silenciosos.

**Comportamiento esperado**:
- Loop procesa uno a uno.
- Todos terminan en `status: "ok"`.
- Summary Log correcto.
- Todos los tags desaparecen.

**Criterio pasa/no-pasa**:
- ✅ Los N contactos se procesan.
- ✅ No hay dependencias raras de orden (contacto 3 no afecta contacto 2).
- ✅ Todos los tags removidos.

---

### Caso 19: Batch con 1 falla intencional

**Setup**: taggear 3 contactos, uno de ellos con datos rotos (ej: borrar el phone Y email en HubSpot temporalmente, o algún otro modo de ruptura).

**Comportamiento esperado**:
- 2 contactos completan OK.
- 1 contacto falla, el sub devuelve error al padre.
- El padre captura el error (continueOnFail) y sigue con el próximo.
- Summary Log: `total: 3, ok: 2, errors: 1`.
- Los 2 OK: tag removido. El 1 con error: tag NO removido.

**Criterio pasa/no-pasa**:
- ✅ El batch completo NO se detiene.
- ✅ El error se registra en Summary Log con detalle.
- ✅ El tag del contacto errado permanece (para reintento en el próximo batch).

**Importancia crítica**: valida el mecanismo de resiliencia. Es el caso más importante de la Tanda 3.

---

### Caso 23: Mapeo de canal etiqueta → valor interno (`Normalize Contacts`)

**Dimensiones**: padre, solo lectura (no toca HubSpot)

**Contexto**: Callbell trae la etiqueta del canal y HubSpot exige el valor interno. Hallazgo del Caso 3: `Ecommerce` (etiqueta) es rechazado, el valor válido es `ecommerce`. Tres canales tienen valor interno distinto a la etiqueta; el resto coincide. `Normalize Contacts` traduce con `CANAL_MAP`.

| Etiqueta (Callbell) | Valor interno (HubSpot) |
|---|---|
| Ecommerce | `ecommerce` |
| Formulario de cotización | `form_quote` |
| Formulario de contacto | `form_contact` |
| Whatsapp, PautaWapp, Referido, Cliente, Email, Teléfono, Otro | igual que la etiqueta |

**Cómo probarlo sin efectos** (corre solo `Normalize Contacts`; nada llega al loop ni al sub):
1. En el padre, abrir `Build Funnel Map`. En el panel de salida elegir "set mock data" (o ejecutar el nodo y pinear la salida), pegar `[{ "funnelMap": {} }]` y pinear. `Normalize Contacts` lee `$('Build Funnel Map')`; si ese nodo no tiene datos, falla con "Node hasn't been executed". Al pinearlo se evita además cualquier llamada a Callbell.
2. Abrir `GET Callbell Contacts`, "set mock data", pegar el mock de abajo y pinear.
3. Abrir `Normalize Contacts` y tocar **Execute step**. Corre solo ese nodo con los datos pineados.
4. Revisar la salida (vista Table o JSON).
5. Al terminar, **quitar el pin de los dos nodos**, sobre todo antes de exportar el workflow.

**No usar "Execute workflow"** con esos pines: el loop llamaría al sub con UUIDs falsos y crearía datos en HubSpot.

```json
[{
  "contacts": [
    { "uuid": "t23-a", "name": "Canal A", "phoneNumber": "+5490000000101", "customFields": { "canal": "Ecommerce" } },
    { "uuid": "t23-b", "name": "Canal B", "phoneNumber": "+5490000000102", "customFields": { "canal": "Formulario de cotización" } },
    { "uuid": "t23-c", "name": "Canal C", "phoneNumber": "+5490000000103", "customFields": { "canal": "Formulario de contacto" } },
    { "uuid": "t23-d", "name": "Canal D", "phoneNumber": "+5490000000104", "customFields": { "canal": "Pauta" } }
  ]
}]
```

**Criterio pasa/no-pasa**:
- ✅ A → `canal: "ecommerce"`, `canalRawInvalido: null`.
- ✅ B → `canal: "form_quote"`. ✅ C → `canal: "form_contact"`.
- ✅ D (valor viejo) → `canal: ""` y `canalRawInvalido: "Pauta"`.
- ❌ Si alguna etiqueta sale sin traducir, FALLA (el deal correspondiente daría 400 en producción).

**Mapeo confirmado** (28/09/2026) contra la propiedad Canal de Negocio en HubSpot (Configuración → Propiedades): son 10 opciones y los nombres internos coinciden con `CANAL_MAP`: `ecommerce`, `form_quote`, `Whatsapp`, `PautaWapp`, `Referido`, `Cliente`, `form_contact`, `Email`, `Teléfono`, `Otro`. Lo que falta es que las etiquetas que emite Callbell sean exactamente las de `CANAL_MAP`; una etiqueta distinta queda vacía y aparece en `canalRawInvalido` del Summary Log.

---

## TANDA 4 — Padre con volumen real

**Objetivo**: validar rendimiento y ausencia de rate limits.
**Prerrequisito**: coordinación con el cliente para taggear ~10-20 contactos.
**Duración estimada**: 30 min + coordinación.

---

### Caso 20: Batch con 10-20 contactos reales

**Setup coordinado con el cliente**.

**Comportamiento esperado**:
- Procesamiento serial (SplitInBatches batchSize 1).
- Duración estimada: ~3-5 segundos por contacto → 1-2 minutos total para 20.
- Sin rate limits de Callbell o HubSpot.

**Criterio pasa/no-pasa**:
- ✅ Todos los contactos procesados o skippeados correctamente.
- ✅ Tiempo total razonable (<3 min).
- ✅ No hay 429 (rate limit) en ningún endpoint.
- ✅ Al día siguiente, el cliente puede ver todos los deals actualizados en HubSpot.

**Si falla algún criterio**: revisar rate limits, considerar `Batch Interval` en el HTTP Request node de Callbell.

---

## Casos que quedan fuera del test explícito

- **Contacto existente por mobilephone**: cubierto por Caso 4 con leve modificación.
- **Deal con múltiples abiertos**: raro en asistencia al viajero. Skipear a menos que el cliente confirme frecuencia.
- **Emojis/caracteres raros en nombre o transcript**: la escape function los maneja.
- **Contactos con `funnelStage` en cada uno de los 7 valores del STAGE_MAP**: probar 1 abierto y 1 terminal cubre las 2 ramas del código. No hace falta probar los 7 individuales.

---

## Preguntas abiertas con el cliente (bloqueantes o semi-bloqueantes)

Antes de dar por cerrada la tanda hay que resolver con el cliente:

1. **Comportamiento con `funnelStage` retrocedido**: si un contacto en HubSpot está en "Oportunidad Ganada" pero en Callbell sigue en "En Avance" (porque el operador nunca lo movió), el sub va a retroceder el deal Ganada → En Avance. ¿Es el comportamiento deseado o hay que agregar un guard?

2. **Sobrescritura de canal seteado a mano en HubSpot**: si un operador seteó el canal en HubSpot directamente y el workflow lo sobrescribe con lo de Callbell, ¿está bien? Hoy sobrescribe.

3. **Higiene del `cant viajeros: 0`**: definir si es dato válido o basura a filtrar.

4. **Migración de contactos históricos con canal viejo**: decidir si el cliente hace limpieza previa (Camino A) o el workflow debe manejar valores viejos como traducción de compatibilidad (Camino B). Hoy vamos por Camino A.

5. **Retroceso de etapa en deals abiertos** (confirmado en la Tanda 1, 28/09/2026): con un deal abierto en "En Avance" y `funnelStage: "Prospecto"` en Callbell, el PATCH movió el deal de En Avance a Prospecto. Hoy Callbell es la fuente de verdad de la etapa. Opciones: (a) dejarlo así, (b) solo permitir avanzar (nunca a una etapa anterior), (c) no tocar la etapa de deals ya existentes. Hay que decidir con el cliente, porque los operadores pueden mover deals a mano en HubSpot.

---

## Orden de ejecución recomendado

1. **Tanda 1** completa (~1hr, sin bloqueos).
2. **Tanda 2** con contactos reales de la base (~1.5hr, sin bloqueos).
3. **Tanda 3** con coordinación mínima (~1hr, ya está el tag definido).
4. **Tanda 4** con coordinación del cliente (~30 min + espera).

**Total estimado sin bloqueos**: 4-5 horas de trabajo puro.
