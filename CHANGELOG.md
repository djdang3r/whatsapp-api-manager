# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.6.1] - 2026-12-26

### Changed
- Repositorio y empaquetado profesionalizados: se deja de versionar `vendor/`, `composer.lock` y archivos de entorno local; se agrega `.gitattributes` para excluir archivos de desarrollo del paquete distribuido.
- `composer.json` limpio: se elimina el campo `version` (la versión se deriva de los tags) y se agregan metadatos de autores, homepage y soporte.
- Documentación corregida: nombre del paquete, avisos de estado y enlaces internos.

### Removed
- `src/ComposerInstaller.php` y scripts de Composer que no se ejecutan al instalar el paquete como dependencia.
- Documentos internos obsoletos de la raíz (`NEXT_STEPS.md`, `GOOGLE_REVIEW_REQUEST.md`, `WEBSITE_DISCLAIMERS.md`, `README-web.md`).

### Compatibility
- Sin cambios de código funcional; cambio compatible hacia atrás.

## [1.6.0] - 2026-11-11

### Added
- `TemplateMessageBuilder::addLocationHeader()` y soporte de `addHeader('LOCATION', [...])` con latitud, longitud, nombre y dirección, como exige Meta para enviar plantillas con header de ubicación.

### Compatibility
- Cambio aditivo y compatible hacia atrás. Las llamadas existentes siguen funcionando; `LOCATION` ahora requiere coordenadas válidas en lugar de enviar un objeto incompleto.


## [1.5.4] - 2026-11-11

### Fixed
- El archivo de preview de un header multimedia conserva una extensión correcta (`png`, `jpg`, `mp4`, `pdf`, etc.) cuando el archivo temporal no trae extensión. Evita publicar una imagen como `.bin` con `application/octet-stream`.

## [1.5.3] - 2026-11-11

### Fixed
- `TemplateMessageBuilder` usa el JSON local de la plantilla aprobada como respaldo cuando Meta ya reportó `APPROVED` pero el webhook todavía no creó la versión local. Evita el falso error "No hay versión aprobada" durante la ventana de sincronización.

## [1.5.2] - 2026-11-11

### Fixed
- `createUploadSession()` normaliza `app_id` con `trim()`. Un `app_id` histórico con espacios hacía que cURL rechazara la URL de Resumable Upload con `URL rejected: Bad path`.
- El `session_id` devuelto por Meta también se normaliza antes de construir la URL de upload.

## [1.5.1] - 2026-11-11

### Fixed
- Si el reemplazo de media no puede guardar el preview local, se elimina la referencia anterior en lugar de mostrar una imagen vieja que ya no coincide con Meta.

## [1.5.0] - 2026-11-10

### Added
- Preview local del header multimedia de plantillas: el paquete guarda una copia pública best-effort en `whatsapp_templates.file`.
- La edición de plantillas conserva, reemplaza o elimina ese preview según el header resultante.

### Fixed
- El header multimedia ya no se sube dos veces: la app pasa la ruta temporal real al builder y el core hace el único Resumable Upload.
- Un fallo al guardar el preview local no bloquea la creación ni la edición de la plantilla.

### Compatibility
- Cambio aditivo y compatible hacia atrás. El payload enviado a Meta no cambia.
- No requiere migración: reutiliza la columna existente `whatsapp_templates.file`.

## [1.4.0] - 2026-11-10

### Added
- Validación de aislamiento WABA↔teléfono en webhooks: cada `entry.id` se propaga al procesamiento y un mensaje/estado se descarta si el `phone_number_id` pertenece a otra WABA.
- Tests `WebhookBatchProcessingTest` para phone/WABA válido y mismatch.

### Fixed
- Un webhook de una WABA con un `phone_number_id` de otra WABA ya no puede procesarse como si perteneciera al tenant equivocado.
- El rechazo deja un warning sin payload ni PII.


## [1.3.7] - 2026-10-30

### Fixed
- `sendMultiProductMessage()` ahora garantiza un `interactive.header` no vacío (máx. 60 caracteres). Meta exige ese campo en `product_list` y respondía `#131009 The parameter interactive['header'] is required` cuando el caller lo omitía.

## [1.3.6] - 2026-10-30

### Added
- `MessageDispatcherService::sendProductCarouselMessage()`: carrusel interactivo de productos del catálogo (`interactive.type = carousel`, cards `type = product`) con 2–10 `product_retailer_id`, cuerpo obligatorio y el `catalog_id` del número emisor. Meta no admite header/footer/buttons en este tipo.

## [1.3.5] - 2026-10-23

### Added
- Dedupe en caché para webhooks de status duplicados: la clave es `message id + status` (con el código de error en `failed`, para distinguir fallos como 131042 vs 131050). TTL configurable con `whatsapp.webhook.status_dedupe_ttl` / `WHATSAPP_WEBHOOK_STATUS_DEDUPE_TTL` (default 86400 s, acotado a 7 días).
- `WebhookIdempotencyTest` cubre replay de `delivered`, secuencia `sent` → `delivered`, payloads malformados, multi-entry/multi-message, fallo transitorio, caída de caché y ausencia de PII/firma en el log del dedupe.

### Fixed
- Los eventos `MessageDelivered`, `MessageRead` y `MessageFailed` ahora se resuelven con `dispatchConfiguredEvent`, igual que `sent`/`deleted`, para tolerar el casing histórico `Scriptdevelop` vs `ScriptDevelop`.
- Un fallo transitorio durante el procesamiento de un status ya no se marca como procesado: la clave de dedupe se escribe solo después de que el handler termina sin excepción, preservando el reintento de Meta.
- Si la caché falla al consultar o escribir la clave, el evento se procesa igual (fail-open), priorizando no perder entregas/lecturas sobre evitar un duplicado.

## [1.3.4] - 2026-10-23

### Added
- Cobertura de webhooks de estado: `phone_number_status_update` emite `PhoneNumberStatusUpdated` y actualiza `meta_connection_status`/`quality_rating` cuando el número existe localmente.
- `message_template_quality_update` y `message_template_components_update` emiten los nuevos eventos `TemplateQualityUpdated` y `TemplateComponentsUpdated` con el payload documentado por Meta.
- `MessageSent` se emite para el status `sent` y `MessageDeleted` para `deleted` (On-Premises).
- `flows` y `message_template_components_update` agregados a `whatsapp.webhook.subscribed_fields` por defecto.

### Fixed
- Los webhooks de plantilla ahora emiten `TemplateApproved`/`TemplateRejected`/`TemplateCreated`; antes solo actualizaban la base local.
- El status `deleted` ya no intenta escribirse en la columna enum `status` (no lo admite); solo dispara su evento.
- El despacho de eventos configurados resuelve el casing histórico `Scriptdevelop` vs `ScriptDevelop` para que las clases se autoloadeen también sin classmap optimizado.
- `WebhookEventCoverageTest` cubre los eventos nuevos con payloads realistas, sin depender de la API de Meta ni de una DB.

## [1.3.3] - 2026-10-22

### Fixed
- Los mensajes `edit`, `revoke` y `system` ejecutaban su handler específico y luego caían en `handleIncomingMessage()`, pudiendo procesarse dos veces. Ahora cada tipo termina su iteración después del handler correspondiente.

### Added
- Test de regresión `WebhookFallThroughTest` que verifica que `edit`/`revoke`/`system` no llegan a `handleIncomingMessage` y que un mensaje `text` normal sí se procesa.

## [1.3.2] - 2026-10-22

### Added
- `whatsapp.webhook.routes_enabled` (`WHATSAPP_WEBHOOK_ROUTES`, default `true`): permite no registrar la ruta legacy `/whatsapp-webhook` cuando la aplicación ya expone su propio endpoint firmado (por ejemplo `/api/v1/webhooks/whatsapp`).

## [1.3.1] - 2026-10-22

### Fixed
- El webhook procesaba únicamente `entry.0.changes.0` y, dentro de ese cambio, solo `messages[0]` o `statuses[0]`. Ahora recorre todos los `entry[]`, `changes[]`, `messages[]` y `statuses[]` del lote, evitando perder eventos cuando Meta agrupa varios mensajes o estados en un mismo POST.

### Added
- Validación opcional de `X-Hub-Signature-256` / `X-Hub-Signature` usando `WHATSAPP_APP_SECRET`. Se activa por defecto cuando el secreto está configurado y se omite cuando no lo está para no romper instalaciones existentes. Las peticiones encriptadas de Flow Endpoint no pasan por esta validación.
- Configuración `whatsapp.webhook.app_secret` y `whatsapp.webhook.verify_signature` (`WHATSAPP_VERIFY_SIGNATURE`, por defecto `true`).
- Tests de regresión para lotes de webhook y firma inválida/válida.

## [1.3.0] - 2026-10-20

### Added
- Evento `CoexistenceHistoryMessageReceived` (`contact`, `message`, `phase`): se dispara por cada mensaje histórico persistido en la sincronización de coexistencia (`history`). No se broadcasta (el historial puede ser voluminoso; el consumidor lo ingiere en cola).
- Evento `CoexistenceContactRecordSynced` (`contact`, `action`, `phoneNumberId`): se dispara por cada contacto persistido en `smb_app_state_sync`, con el número que originó la sincronización para resolver la empresa.
- Ambos permiten puentear el historial y los contactos de coexistencia a las tablas propias de una aplicación (antes solo los ecos SMB disparaban eventos y el historial/contactos quedaban aislados en las tablas del paquete).

## [1.2.0] - 2026-10-20

### Added
- `registerPhoneForCloudApi()`: registra un número en la Cloud API (`POST /{phone_number_id}/register`) con `messaging_product` y el PIN de verificación en dos pasos. Deja el número `CONNECTED` para enviar/recibir mensajes.
- `updateTwoStepPin()`: cambia o establece el PIN de verificación en dos pasos (`POST /{phone_number_id}`).
- Endpoint `REGISTER_PHONE = '{phone_number_id}/register'` en `Endpoints`.
- Migración `meta_connection_status` + `meta_status_checked_at` en `whatsapp_phone_numbers`: estado reportado por Meta, separado del `status` interno.
- `WhatsappPhoneNumber`: helpers `isMetaConnected()` y `needsRegistration()`, más `$fillable`/casts de los nuevos campos.
- Exposición de los nuevos métodos en `AccountRegistrationService`, `WhatsappManager` y la fachada `Whatsapp`.
- Documentación (es/en) para registrar el número en la Cloud API y cambiar el PIN.

### Changed
- Documentación: se aclara que `registerPhone()` es un método legado que hace `GET primary_funding_id` y **no** registra el número.

## [1.1.84] - 2026-10-15

### Fixed
- El mensaje de **catálogo completo** enviaba `interactive.action.parameters.catalog_id`, que Meta rechaza con `Unexpected key "catalog_id" on param "interactive.action.parameters"`. El formato documentado es solo `action.name = "catalog_message"` (el catálogo lo determina la configuración de comercio del número), así que se elimina ese parámetro.

## [1.1.83] - 2026-10-15

### Fixed
- `sendSingleProductMessage()` guardaba el texto del mensaje en la columna `json` de `whatsapp_messages`, que es de tipo JSON, y la inserción fallaba con `SQLSTATE[22P02]: invalid input syntax for type json` (p. ej. `Token "Hola" is invalid`). Ahora se codifica igual que en los envíos de lista y catálogo.

## [1.1.82] - 2026-10-15

### Fixed
- `sendSingleProductMessage()` enviaba un payload en el formato antiguo (`data.product`) que la API de Meta rechaza. Ahora usa el mensaje interactivo documentado: `interactive.type = "product"` con `action.catalog_id` y `action.product_retailer_id` (y `body`/`footer` opcionales). Backward compatible: el método y sus parámetros no cambian.
- `WhatsappPhoneNumber`: `catalog_id` añadido a `$fillable`. El modelo tenía la columna pero no era asignable en masa, así que `update(['catalog_id' => ...])` fallaba en silencio y el número quedaba sin catálogo.

## [1.1.79] - 2026-07-05

### Added
- `TemplateBuilder::addAuthenticationBody(bool $addSecurityRecommendation)`: agrega un componente BODY para plantillas de autenticación sin `text`, usando `add_security_recommendation` como exige la API de Meta.
- `TemplateBuilder::addAuthenticationFooter(?int $codeExpirationMinutes)`: agrega un componente FOOTER para plantillas de autenticación sin `text`, usando `code_expiration_minutes` como exige la API de Meta.
- `TemplateBuilder::addOtpButton()` expandido: ahora acepta `autofill_text`, `package_name`, `signature_hash`, `supported_apps[]` (máx 5), y `zero_tap_terms_accepted`. Validación completa de formatos de package_name y signature_hash.
- `TemplateEditor`: sobreescritura de `addAuthenticationBody()` y `addAuthenticationFooter()` con el mismo patrón `hasBody()`/`hasFooter()` usado en el editor.

### Changed
- `addOtpButton()`: los parámetros nuevos son opcionales — backward compatible con código existente que solo pasa `$text` y `$otpType`.

## [1.1.78] - 2026-06-09

### Added
- `FlowCryptoService::getDecryptedAesKey()`: expone la llave AES desencriptada para que el caller pueda usarla en `encryptResponse()`.


## [1.1.77] - 2026-06-09

### Fixed
- `FlowCryptoService`: RSA-OAEP ahora usa SHA-256 para el digest (requerido por Meta). En PHP 8.5+ se usa el parámetro nativo `$digest_algo='sha256'`. En versiones anteriores se usa phpseclib3 como fallback.
- `FlowCryptoService::encryptResponse()`: invierte todos los bits del IV antes de encriptar (requerido por Meta WhatsApp Flows).

## [1.1.76] - 2026-05-11

### Added
- `TemplateBuilder::addOtpButton()`: adds an OTP button (COPY_CODE or ONE_TAP) for AUTHENTICATION templates. Required by Meta API v25.0 for authentication template creation.

### Fixed
- `TemplateBuilder::save()`: removed `parameter_format` from POST body when creating templates (read-only field in v25.0).

## [1.1.74] - 2026-05-11

### Added
- `WhatsappService::setCatalogVisibility()`: configura la visibilidad del ícono del catálogo en el encabezado del chat de WhatsApp via `POST /{phone_number_id}/whatsapp_commerce_settings` con parámetro `is_catalog_visible`.
- `WhatsappService::getCatalogSettings()`: obtiene la configuración actual de comercio (`is_catalog_visible`, `is_cart_enabled`) via `GET /{phone_number_id}/whatsapp_commerce_settings`.
- Endpoint `WHATSAPP_COMMERCE_SETTINGS` en `WhatsappApi\Endpoints`.

## [1.1.72] - 2026-05-06

### Fixed
- Migration `add_meta_business_id`: changed `after('company_id')` to `after('whatsapp_business_id')` because `company_id` is added by the host project, not the package.

## [1.1.71] - 2026-05-05

### Fixed
- Revert `owner_business_id` from `getBusinessAccount()` fields — this field doesn't exist in the REST API `GET /{waba_id}`. It's only available in webhook payloads. Prevents `(#100) Tried accessing nonexisting field` error.

## [1.1.70] - 2026-05-05

### Added
- `WhatsappService::getBusinessAccount()`: added `owner_business_id` to API fields request. This field returns the Meta Business Manager ID that owns the WABA.
- `AccountRegistrationService::upsertBusinessAccount()`: saves `owner_business_id` as `meta_business_id` on WABA records, enabling catalog-WhatsApp linking by Business Manager.

## [1.1.69] - 2026-05-05

### Added
- Migration: `meta_business_id` column + index on `whatsapp_business_accounts` table. Enables linking WABAs to specific Meta Business Managers for catalog-WhatsApp connection filtering.
- Model: `meta_business_id` added to `WhatsappBusinessAccount::$fillable`

## [1.1.68] - 2026-04-30

### Fixed
- **Evento `TemplateMessageSent` envuelto en try/catch**: Un fallo en el listener `CreateFlowSessionOnTemplateSent` (u otro listener registrado) ya no rompe la respuesta HTTP al frontend. El mensaje ya fue enviado a Meta — el error solo se loguea como warning.

## [1.1.67] - 2026-04-30

### Added
- **Sesiones proactivas de Flow al enviar templates**: Al enviar un template con botón FLOW, el paquete ahora crea automáticamente una `WhatsappFlowSession` con `flow_id` correcto antes de que el usuario abra el flow. Esto garantiza que cuando llegue el `nfm_reply`, `findOrCreateSession` encuentre la sesión existente por `flow_token` y las respuestas queden vinculadas al flow correcto en la vista de datos.
- Nuevo evento `TemplateMessageSent` despachado al final de `TemplateMessageBuilder::sendMessage()` tras respuesta exitosa de Meta.
- Nuevo listener interno `CreateFlowSessionOnTemplateSent` que detecta botones FLOW en el payload y llama a `FlowSessionService::createProactive()` automáticamente.
- Métodos helper públicos en `TemplateMessageBuilder`: `getPhone()`, `getContact()`, `getRecipientPhone()`, `getFlowButtons()`, `getButtonToken()`.
- Constructor de `TemplateMessageSent` actualizado para aceptar el builder + payload + response (backward compatible con el modo array simple).

### Changed
- `TemplateMessageSent` ahora soporta dos modos de construcción: array simple (legacy) y builder + payload + response (nuevo).

## [1.1.66] - 2026-04-29

### Added
- Soporte para webhook `PHONE_NUMBER_REMOVED` en `BaseWebhookProcessor.handleAccountUpdate()`
- Método `handlePhoneNumberRemoved()`: soft-deletea el registro local cuando Meta elimina un número

### Fixed
- Los números eliminados desde Meta ya no caen en "Unhandled account update event"
- Al recibir `PHONE_NUMBER_REMOVED`, se marca `status=removed`, `fully_removed_at` y se aplica soft-delete
- Previene que números desvinculados interfieran con health checks y publicación de flows

## [1.1.65] - 2026-04-28

### Fixed
- **FlowEditor**: Mejora en el procesamiento del JSON del editor visual para asegurar que los objetos se traten como objetos (`stdClass`) y no como arreglos asociativos al validar la pantalla terminal. Esto garantiza que los objetos vacíos `{}` se preserven correctamente en el JSON final enviado a Meta.

## [1.1.64] - 2026-04-28

### Fixed
- **FlowBuilder & FlowEditor**: Ahora se asegura automáticamente que al menos una pantalla terminal tenga la propiedad `success: true`, cumpliendo con los requisitos de validación de Meta ("At least one terminal screen must have property 'success' set as true").

## [1.1.63] - 2026-04-28

### Fixed
- **FlowBuilder::save()**: Ahora establece `application_id`, `application_name` y `application_link` al crear un flow localmente usando `META_CLIENT_ID` de la configuración. Esto previene el error "You need to connect a Meta app to the Flow before you can publish it" cuando se publican flows creados desde la aplicación.

## [1.1.62] - 2026-04-28
- Version bump.

## [1.1.58] - 2026-04-27

### Fixed
- **WhatsappFlow Model**: Added `setStatusAttribute` mutator to normalize status to lowercase before saving, preventing PostgreSQL check constraint violations when Meta returns uppercase values (e.g., `PUBLISHED`).
- **FlowService**: `storeOrUpdateFlow()` now uses `strtolower()` on status from Meta API. Also fixed hardcoded `PUBLISHED`/`DEPRECATED` values to use lowercase.

### Changed
- **Constraint Compatibility**: Enum in migration uses lowercase values only; normalization is handled by the model mutator for cross-database compatibility (MySQL and PostgreSQL).

## [1.1.57] - 2026-04-25

### Added
- **AutoFlowHandler**: Emisión del evento `FlowSessionCompleted` al cerrar un flujo por falta de siguiente pantalla.

## [1.1.56] - 2026-04-19
### Added
- Nuevo método `FlowService::updateFlow()` para sincronizar metadatos (como `endpoint_uri`) con la API de Meta.

## [1.1.55] - 2026-04-19

### Changed
- **FlowService**: Mejorada la propagación de excepciones en el método `publishFlow` para preservar el tipo de excepción original y facilitar el debugging.
- **Versión**: Bump de versión a 1.1.55.

## [1.1.54] - 2026-04-07

### Refactor
- **Endpoints de Encriptación**: Simplificación de la construcción de URLs en `FlowService` delegando el prefijo de URL base y versión al `ApiClient`.

### Changed
- **Consulta de Llaves de Encriptación**: Se añadió el parámetro `fields` (`business_public_key,business_public_key_status`) a los métodos `getBusinessPublicKeyStatus` y `getPhoneNumberPublicKeyStatus` para asegurar que Meta retorne los metadatos completos de la llave.

## [1.1.53] - 2026-04-07

### Added
- **Soporte Completo Multi-Tenant para Encriptado de Flows**:
  - Comando `php artisan whatsapp:generate-keys`: Nueva opción `--account-id=` para guardar el par de claves RSA en un almacenamiento seguro particionado (`storage/app/whatsapp/flows/keys/{accountId}`) evitando usar el `public` disk.
  - `BaseWebhookProcessor`: Añadido hook dinámico escalable `resolvePrivateKeyPath(Request $request)` que permite inyectar dinámicamente y al vuelo la clave RSA desde tu base de datos o almacenamiento aislado antes de desencriptar Data Channels multi-tenant.

## [1.1.52] - 2026-04-07

### Added
- **Soporte Multi-Tenant en FlowCryptoService**: Refactorización para permitir cargar llaves privadas `.pem` a nivel de cuenta (`loadForAccount()`) o ruta personalizada (`loadFromPath()`), abandonando el formato de inyección forzada del singleton. Mantiene compatibilidad hacia atrás mediante `ensureKeyLoaded()` usando el path legacy.

## [1.1.51] - 2026-04-06

### Added
- **Gestión de Llaves Públicas para Flow Endpoints**: Añadidos métodos `getPhoneNumberPublicKeyStatus()` y `setPhoneNumberPublicKey()` en `FlowService` para la gestión y carga de la llave asimétrica (`business_public_key`) en WhatsApp Business, requerida obligatoriamente para desencriptar peticiones de Data Exchange hacia tu Webhook.

## [1.1.50] - 2026-04-06

### Fixed
- **Migraciones de Estadísticas de Flujo**: Añadido `Schema::dropIfExists('whatsapp_flow_screen_stats')` en la migración para garantizar la idempotencia al ejecutar o refrescar las migraciones.

## [1.1.49] - 2026-04-06

### Fixed
- **Migraciones de Estadísticas de Flujo**: Corrección en nombre de clave única compuesta en la migración `create_whatsapp_flow_screen_stats_table` para no exceder el límite de 64 caracteres de MySQL (`flow_screen_stats_unique`).

## [1.1.48] - 2026-04-06

### Fixed
- **Configuración de Acciones de Flow**: Corrección en migración de `whatsapp_flow_actions` permitiendo que el campo `config` sea nulo a nivel base de datos, y establecimiento de default attribute a array vacío en el modelo `WhatsappFlowAction`.

## [1.1.47] - 2026-04-06

### Added
- **Arquitectura de WhatsApp Flows Endpoint (Data Channel):** Implementación integral para habilitar los endpoints de flujos (Data Exchange).
  - Interfaces `FlowEndpointHandlerInterface` y `FlowActionHandlerInterface`.
  - `FlowEndpointRouter` y `FlowActionDispatcher` para delegar de forma dinámica las peticiones según la configuración persistida en el WABA.
  - Modelos `WhatsappFlowEndpointConfig` y `WhatsappFlowAction`.
- **Persistencia de Sesiones y Analíticas de Flow:**
  - Migraciones para enriquecimiento de `whatsapp_flow_sessions` (datos de contexto y finalización stateful) y `whatsapp_flow_responses`.
  - Tabla de métricas de pantallas: `whatsapp_flow_screen_stats` y modelo `WhatsappFlowScreenStats` para monitorizar abandono y éxito en multi-step flows.
  - Captura y registro de sesión desde Webhooks de manera pasiva (`FlowSessionService`).
- **Evento de Sistema:** Emisión automática del evento `FlowSessionCompleted` desde `BaseWebhookProcessor` al culminar el ciclo nfm_reply final.
- **Integración fluida en `TemplateEditor`:** Extensión del método `addFlowButton()` con parámetros explícitos para soporte `DATA_EXCHANGE`, `navigateScreen` y `flowIcon`.
- **Integración de Servicios y Providers:** Carga de los nuevos controladores, inyector de dependencias (IoC/DI bindings) en `WhatsappServiceProvider` y configuración extendida en `whatsapp.php`.

## [1.1.46] - 2026-04-05

### Added
- **`FlowMediaService::processFlowMedia()`** — procesamiento completo de archivos multimedia enviados por `PhotoPicker` / `DocumentPicker` en el flujo `nfm_reply`. Recibe un ítem `{ id, file_name, mime_type, sha256 }`, llama a Meta Graph API para obtener `cdn_url` + `encryption_metadata`, y ejecuta el algoritmo de validación y descifrado completo definido por Meta.
- **`FlowMediaService::processInlineMedia()`** — procesamiento para el caso del `data_exchange` endpoint, donde el ítem ya contiene `cdn_url` y `encryption_metadata` inline (sin necesidad de llamar a la API de Meta).
- **`FlowMediaService::fetchMediaMetadata()`** — llamada a `GET /{media_id}` en Meta Graph API con Bearer token del número de teléfono para recuperar `cdn_url` y `encryption_metadata`.

### Changed
- **`FlowMediaService` reescrito completamente** con el algoritmo correcto según la especificación oficial de Meta para archivos del CDN de WhatsApp:
  1. `SHA256(cdn_file) == encrypted_hash` — valida integridad del archivo descargado.
  2. `HMAC-SHA256(hmac_key, iv || ciphertext)[0:10] == hmac10` — valida autenticidad (los últimos 10 bytes del archivo CDN son el HMAC truncado).
  3. `AES-256-CBC(encryption_key, iv, ciphertext)` + pkcs7 unpadding automático — descifra el contenido.
  4. `SHA256(decrypted) == plaintext_hash` — valida integridad del archivo descifrado.
- **`handleFlowResponseMessage()` reescrito** con soporte dual para ambas estructuras de respuesta de Meta:
  - **nfm_reply**: `photo_picker` / `document_picker` como arrays de `{ id, file_name, mime_type, sha256 }` — requiere llamada a Meta API por `media_id`.
  - **data_exchange endpoint**: ítem con `cdn_url` + `encryption_metadata` inline.
  - El `$whatsappPhone` se resuelve desde `metadata['phone_number_id']` (consistente con todos los demás handlers del webhook processor). Funciona con contactos BSUID y no-BSUID sin cambios, ya que la identificación del teléfono de negocio siempre viene en `metadata`.
  - Los archivos procesados se inyectan en `flow_data` bajo la clave `{campo}_files` para acceso directo desde el evento de finalización.
  - Log de warning cuando el phone no se puede resolver, consistente con `handleEditMessage`, `handleRevokeMessage` y `handleSystemMessage`.

## [1.1.45] - 2026-04-04

### Added
- **`FlowEditor::setRawJsonStructure(string $jsonString): self`** — nuevo método para inyectar el JSON de un flow ya encodificado como string. Permite que editores visuales externos (o cualquier sistema que genere el JSON completo) suban el JSON directamente a Meta sin que PHP lo re-parsee como array y pierda los objetos vacíos `{}`. Cuando está seteado, `save()` omite `buildFlowJson()` y usa el string tal como está.

### Changed
- **`FlowEditor::save()` refactorizado:** reemplaza la implementación con cURL directo por el `ApiClient` del paquete (multipart upload), siendo consistente con `FlowBuilder::save()`. Admite dos rutas: (1) JSON raw via `setRawJsonStructure()` — preserva `{}` correctamente; (2) JSON construido via `buildFlowJson()` — flujo de edición fluida existente. La actualización de metadatos es ahora condicional — solo se dispara si `name` está seteado.
- **`TemplateBuilder::addFlowButton()` — nuevo parámetro `$flowIcon`:** Se agrega `?string $flowIcon = null`. Valores válidos: `DEFAULT`, `DOCUMENT`, `PROMOTION`, `REVIEW`. Valores no reconocidos se ignoran silenciosamente.

### Fixed
- **Objetos vacíos `{}` en JSON de Flows:** PHP convertía `data: {}` y `payload: {}` en arrays vacíos al pasar por `json_decode($json, true)` + `json_encode`. Meta rechazaba el JSON con *"Expected property 'data' to be of type 'object' but found 'array'"*. Resuelto con `setRawJsonStructure()` que acepta el string pre-encodificado sin re-parseo.

## [1.1.44] - 2026-04-02

### Changed
- **Documentación técnica exhaustiva de botones Flow:** Sección de *Crear Plantillas Atadas a WhatsApp Flows* en `04-plantillas.md` completamente reescrita. Ahora incluye: pre-requisito de status del flujo, tabla de parámetros por método, tabla de errores comunes y ejemplos completos para las tres variantes (`addFlowButton`, `addFlowButtonByName`, `addFlowButtonByJson`).
- **PHPDoc mejorado en `TemplateBuilder`:** Los métodos `addFlowButtonByName()` y `addFlowButtonByJson()` ahora tienen documentación inline exhaustiva con descripción de parámetros, valores esperados, excepciones posibles y ejemplos de uso.

## [1.1.43] - 2026-04-01

### Changed
- **`addFlowButtonByName()` robusto con validación real:** El método ahora busca el flujo en la base de datos local por nombre exacto usando `WhatsappModelResolver::flow()`. Valida que el flujo exista, que no haya duplicados (si los hay, lanza excepción con los `wa_flow_id` disponibles para usar `addFlowButton()` en su lugar), y que el flujo esté en estado `approved` o `published` antes de construir el botón. El payload ahora envía el `flow_id` real (no el `flow_name`) para compatibilidad correcta con la API de Meta.

## [1.1.42] - 2026-04-01

### Fixed
- **Valor de `flowAction` corregido a mayúsculas en botones Flow:** El valor por defecto del parámetro `$flowAction` en los métodos `addFlowButton()`, `addFlowButtonByName()` y `addFlowButtonByJson()` de `TemplateBuilder` era `'navigate'` (minúsculas), lo cual es rechazado por la API de Meta. Corregido a `'NAVIGATE'` (mayúsculas) para cumplir con la especificación oficial.

## [1.1.41] - 2026-04-01

### Fixed
- **Detección automática de formato de imagen QR:** El método `downloadImage()` de `QrCodeService` ya no depende únicamente del parámetro `$format` para determinar la extensión del archivo a guardar. Ahora inspecciona el `Content-Type` del response HTTP de Meta para detectar si la imagen enviada es `image/svg+xml` o `image/png`, asignando correctamente la extensión y el campo `qr_image_format` en el modelo. Si el Content-Type no es concluyente, cae de vuelta al parámetro recibido como fallback.

## [1.1.40] - 2026-04-01

### Fixed
- **Campo `code` faltante en endpoints QR:** Los métodos `syncAll()` y `get()` de `QrCodeService` no incluían el campo `code` en los `fields` solicitados a Meta. Esto causaba que el hash identificador del QR no llegara en la respuesta y el modelo quedara con el campo `code` vacío. Se añadió `code` al listado de fields en ambos endpoints.

## [1.1.39] - 2026-04-01

### Changed
- **Automatización de Descargas QR:** El método `downloadImage()` fue refactorizado para requerir que la URL de Meta (`qr_image_url`) ya exista en la base. A cambio, los métodos de persistencia `create()`, `get()` y `syncAll()` ahora interceptan y ejecutan la descarga física de la imagen de forma nativa y automática. Esto permite popular el atributo local en disco `qr_image_path` inmediatamente tras crear o recuperar el QR sin requerir procesos paralelos.

## [1.1.38] - 2026-04-01

### Added
- **Descarga Física de Códigos QR:** Incorporado el método `Whatsapp::qrCode()->downloadImage($phoneNumberId, $codigoHash, $format)` para descargar activamente el código QR desde Meta (vía URL firmada) y persistirlo automágicamente en disco local mediante `Storage::disk('public')`. El modelo `WhatsappQrCode` ahora almacena correctamente la ruta en disco en `qr_image_path`.
- **Limpieza Ecológica de QRs:** El método `delete()` de `QrCodeService` fue extendido para revisar e interceptar el disco duro; ahora borra simultáneamente el archivo físico SVG/PNG remanente antes de eliminar el modelo local en base de datos.

## [1.1.37] - 2026-04-01

### Fixed
- **Error 403 en obtención de cuenta:** Se extrajo el campo `primary_funding_id` de la petición general de `getBusinessAccount()`, ya que Meta requiere permisos de BSP (*Business Solution Provider*) para accederlo, bloqueando el registro a usuarios normales. Ahora se solicita mediante el nuevo método `getBusinessAccountFundingId()` gestionado de forma segura ("fail-safe") en el proceso de registro.

## [1.1.36] - 2026-04-01

### Added
- **Soporte de Métodos de Pago en Cuenta:** Campo `primary_funding_id` añadido al modelo `WhatsappBusinessAccount` y sincronizado en el alta de cuenta y actualización. Agregado el método utilitario `$account->hasPaymentMethod()` para validar rápidamente si la cuenta tiene tarjeta de crédito asociada.

## [1.1.35] - 2026-04-01

### Added
- **Eventos BSUID (`UserIdUpdated`):** Alta del evento y el respectivo procesamiento de webhooks (`user_id_update`) cuando un contacto cambia su identificador BSUID de forma remota.
- **Optimizaciones en Templates:** Mejoras en `TemplateBuilder` y `TemplateMessageBuilder` para el parseo de constructores comerciales y despachos de mensajes encapsulados.

## [1.1.34] - 2026-04-01

### Fixed
- **FlowService:** Eliminación del campo `json_structure` de los `fields` solicitados a la API de Meta (líneas 67 y 166) para prevenir errores HTTP 400.
- **WhatsappTemplateController:** La sincronización de flows ahora es un efecto secundario seguro (*safety net*). Si falla la llamada a Meta durante el `show()`, la excepción se loguea suavemente y la página de templates carga con los datos locales en lugar de fallar.

## [1.1.33] - 2026-04-01

### Added
- **Plantillas Commerce Avanzadas (Creación):** Inyección de constructores paramétricos interactivos en `TemplateBuilder`. Soporte pleno para generación automática vía Meta de `addCarousel(Closure)`, `addLimitedTimeOffer()`, `addCatalogButton()`, `addMpmButton()`, `addSpmButton()`, `addCopyCodeButton()`.
- **Plantillas Commerce Avanzadas (Envío):** Resolutores de variables anidadas en `TemplateMessageBuilder` vía subclases fluidas. Añadidos `CommerceSectionBuilder` y `CarouselMessageBuilder` para permitir closures profundos como `addCarouselCards(Closure)` y `addMpmButton(title, Closure)`. Permite enviar secuencias de carrusel (hasta 10 tarjetas) o productos MPM (30 skus) limpiamente.
- **Soporte SPM y Tiempo Limitado (LTO):** Nuevos inyectores en el payload final `addHeaderProduct(product, catalog)` y `addLimitedTimeOfferExpiration(ms)`.

### Fixed
- **Perfil empresarial opcional en registro:** `AccountRegistrationService::processPhoneNumberProfile()` ya no bloquea el registro cuando Meta no permite acceder al perfil (error #131000 u otro). Se loguea como warning y continúa.

## [1.1.32] - 2026-04-01

### Added
#### Perfil de empresa y cuenta oficial
- **Actualización de perfil de empresa:** `WhatsappService::updateBusinessProfile()` — POST a `/{phone_number_id}/whatsapp_business_profile`. Actualiza `about`, `address`, `description`, `email`, `vertical`, `profile_picture_handle` y `websites`. Sincroniza campos escalares en la BD local tras éxito.
- **Actualización de foto de perfil de empresa en un paso:** `WhatsappService::updateBusinessProfilePicture()` — recibe la ruta local del archivo, gestiona internamente la sesión de carga y el upload a Meta, y aplica el handle resultante al perfil.
- **Solicitar cambio de nombre visible:** `WhatsappService::updateDisplayName()` — POST `new_display_name` al endpoint del número. Persiste el nombre y estado `PENDING_REVIEW` en BD hasta que el webhook `phone_number_name_update` notifique la decisión final.
- **Consultar nombre visible en revisión:** `WhatsappService::getDisplayNamePendingStatus()` — GET `new_display_name` y `new_name_status` desde la API; sincroniza en BD.
- **Campos `new_display_name` y `new_name_status`** en `whatsapp_phone_numbers` para reflejar el estado de la solicitud de nombre pendiente de aprobación.
- **Solicitar Cuenta de Empresa Oficial (OBA):** `WhatsappService::requestOfficialBusinessAccount()` — POST a `/{phone_number_id}/official_business_account` con supporting links, país de operación, marca principal e idioma.
- **Consultar estado OBA:** `WhatsappService::getOfficialBusinessAccountStatus()` — GET `oba_status` e `is_official_business_account` desde la API; sincroniza en BD.
- **Campo `oba_status`** en `whatsapp_phone_numbers` — valores posibles: `NOT_STARTED`, `PENDING`, `APPROVED`, `REJECTED`.
- **GET WABA enriquecido:** `getBusinessAccount()` ahora solicita `currency`, `country` y `status` además de los campos existentes.
- **Constante `Endpoints::OFFICIAL_BUSINESS_ACCOUNT`** — `{phone_number_id}/official_business_account`.
- **`FUTURE_PROPOSALS.md`** — roadmap de funcionalidades planificadas para BSP y operadores multi-tenant (Embedded Signup, líneas de crédito, permisos multi-tenant, etc.).

#### BSUID — Business-Scoped User ID (efectivo 31/03/2026)
- **Soporte BSUID:** Implementación completa del nuevo identificador BSUID de WhatsApp. Es único por usuario/portfolio y reemplaza al `wa_id` cuando el usuario activa la función de nombre de usuario.
- **Campo `bsuid` en contactos:** Nueva columna `bsuid` (varchar 150, única, indexada). También `parent_bsuid` (para portfolios vinculados) y `username` (nombre de usuario de WhatsApp).
- **Campos BSUID en mensajes:** `from_bsuid`, `from_parent_bsuid`, `recipient_bsuid` y `parent_recipient_bsuid`.
- **Campo `username` en perfiles de contacto:** Nueva columna `username` en `whatsapp_contact_profiles`.
- **Resolución de contactos BSUID-first:** El webhook processor resuelve contactos priorizando `bsuid`, con fallback a `wa_id` para contactos existentes. Crea contactos nuevos cuando solo existe el BSUID.
- **Campos opcionales:** `phone_number`, `country_code` en contactos y `message_from` en mensajes ahora aceptan `NULL` — necesario para usuarios con número oculto.
- **Infraestructura para envío por BSUID:** `sendViaApi()` construye payload con `recipient` cuando se provee BSUID. Los métodos públicos de envío se actualizarán cuando WhatsApp habilite la API en mayo 2026.
- **Bloqueo/desbloqueo por BSUID:** `BlockService` detecta automáticamente formato BSUID (`CC.XXXXX`) y construye el payload correcto (`user_id` vs `user`).
- **Nuevo evento `BusinessUsernameUpdated`:** Webhook `business_username_update`. Canal: `whatsapp.business`, alias: `business.username.updated`.
- **Soporte `user_changed_user_id`:** Nuevo tipo de mensaje de sistema que se dispara cuando un usuario cambia de número y su BSUID se regenera. Persiste el nuevo BSUID en el contacto.
- **`UsernameService`:** Gestión del nombre de usuario del negocio — `setUsername()`, `getUsername()`, `deleteUsername()`, `getUsernameSuggestions()`.
- **`MessageResponse` DTO extendido:** Nuevos campos `waId`, `bsuid`, `parentBsuid` y `recipientId` leídos de `contacts[0]` en la respuesta de la API.
- **BSUID en webhooks de estado:** `handleStatusUpdate()` actualiza `bsuid` y `parent_bsuid` del contacto cuando el webhook incluye el array `contacts`.
- **`Contact::getBsuidOrWaId()`:** Helper que retorna BSUID si existe, `wa_id` si no. Usado por `blockOn()` y `unblockOn()`.

### Changed
- **Refactor QrCodeService:** Uso de named parameters de PHP 8 para solicitudes HTTP POST, mejorando la seguridad y legibilidad en las llamadas a la API.

## [1.1.31] - 2026-03-30

### Changed
- **Desacople Arquitectónico en FlowService:** Se han removido las restricciones de tipos estrictos que obligaban a inyectar directamente `WhatsappBusinessAccount` y `WhatsappFlow` (comentando esos _use_). Ahora se ha flexibilizado a `Illuminate\Database\Eloquent\Model` para permitir usar modelos customizados o sobreescritos sin reventar por un fatal error de PHP.

## [1.1.30] - 2026-03-30

### Added
- **Fusión de la rama Main / PR 97 (Gestión Media de Plantillas Local):** Automatización de descargas en caliente de recursos provenientes de Meta a través de webhooks para el modelo `TemplateVersionMediaFile`.

#### Funcionalidades previas
- **Webhooks Overrides:** Soporte explícito e integrado para reescribir webhooks a nivel WABA y número de teléfono de forma opcional (` WhatsappService::overrideWabaWebhook()`, `WhatsappService::overridePhoneWebhook()`, etc.).
- **Nativo WhatsApp Flows (Send):** Inyección para armar dinámicamente JSONs de mensajes interactivos tipo Flow (`MessageDispatcherService::sendViaApi()`). Incluye el helper público de primer nivel `sendInteractiveFlowMessage()`.
- **Configuración Global de Flows:** Los JSONs de compilación en `FlowBuilder` ya no usan valores fijos. Ahora implementan la versión `7.3` para el framework de interfaz y `3.0` como Data API directamente leyendo desde la variable central `config('whatsapp.flows.*')`.
- **Clonado y Redirecciones de Endpoint:** Extensión de interfaz fluida en `FlowBuilder` para incrustar `->cloneFlowId()` y `->endpointUri()` en las llamadas iniciales del REST hacia Meta.
- **Endpoint Meta Migrate Flows (`MIGRATE_FLOWS`):** Se mapeó la constante dentro de la capa `Endpoints.php` y se abstrajo la llamada interna en `FlowService::migrateFlows()` para forzar transiciones operativas de templates entre WABAs distintas.
- **Clonado y Redirecciones de Endpoint:** Extensión de interfaz fluida en `FlowBuilder` para incrustar `->cloneFlowId()` y `->endpointUri()` en las llamadas iniciales del REST hacia Meta.
- **Endpoint Meta Migrate Flows (`MIGRATE_FLOWS`):** Se mapeó la constante dentro de la capa `Endpoints.php` y se abstrajo la llamada interna en `FlowService::migrateFlows()` para forzar transiciones operativas de templates entre WABAs distintas.
- **Refresco de Tokens Visuales de Flujos (`Get Preview URL`):** Agregada la macro utilitaria `FlowService::getFreshPreviewUrl()` para inyectar forzadamente `fields=preview.invalidate(true)`, regenerar previsualizaciones y persistirlas en base de datos.
- **Ciclo de Vida Extendido de Flows (Delete, Deprecate, Assets):** Incorporación de las utilidades vitales `FlowService::delete()` (borra de Meta y de base local), `FlowService::deprecate()` (cambia el status a DEPRECATED preservando modelo) y `FlowService::getFlowAssets()` (obtención de URLs de archivos publicadas).
- **Soporte para envíos Draft de Flows:** Inyección del parámetro `mode` estructurado en `MessageDispatcherService`
- Soporte para Códigos QR (`/message_qrdls`) mediante el Wrapper Facade `Whatsapp::qrCode()`. Permite sincronizar colecciones remotas, crear, actualizar pre-textos y depurar en cascada.
- Modelo Eloquent `WhatsappQrCode` anidado al número telefónico y autodescubierto en el service container.
- Soporte oficial para enviar Flows en versión `Draft` utilizando el parámetro `mode` en la capa de despacho (útil para QA manual de Flows no publicados).
- Capacidad fluida de inyectar botones de formulario a plantillas remotamente utilizando Nombres y Data JSON mediante `addFlowButtonByName` y `addFlowButtonByJson` en el Builder.
- Dispatch dinámico de inyección contextual mediante la llave de action `flow_token` y `flow_action_data` para template interaction views.
- **Creación polimórfica de Botones Flow en Plantillas:** Refactorización de `TemplateBuilder` inyectando los constructores `addFlowButtonByName()` y `addFlowButtonByJson()` (además de soporte dinámico para `navigate_screen`).
- **Despacho Avanzado de Plantillas para Flows:** Creación del inyector `addFlowActionData()` en `TemplateMessageBuilder` para atar tokens (`flow_token`) y payload dinámico (`flow_action_data`) al momento exacto de enviar una plantilla tipo FLOW a un usuario final.
- **Soporte de Reactivación de Plantillas (Unpause):** Funcionalidad `TemplateService::unpauseTemplate()` añadida para reanudar campañas que hayan sido penalizadas por Facebook por interacciones negativas (vía API `/{template_id}/unpause`).
- **Soporte de Monitoreo de Calidad:** Funcionalidad `TemplateService::getQualityScore()` añadida para vigilar el estado interactivo (`GREEN`, `YELLOW`, `RED`, `UNKNOWN`) de una plantilla antes de que Meta aplique pausas en caliente (`/{template_id}?fields=quality_score`).
- **Anulación Dinámica de URL en Plantillas:** Agregado método constructor `TemplateMessageBuilder::addTapTargetConfiguration()` para sobrescribir (en tiempo real de envío) los botones de destino de enlaces promocionales para plantillas CTA sin re-crear templates fijos.
