# Credenciales por rol
Usuarios cargados al iniciar el BFF:

| Rol           | Usuario   | Contraseña   | Camiones visibles en *Seguimiento*                                    | Donaciones visibles por camión                                                                                                           |
| ------------- | --------- | ------------ | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Administrador** | admin     | admin        | -                                                                     | -                                                                                                                                        |
| **Donante**       | juan      | donante      | ABC-123<br>DEF-456<br>GHI-789<br>JKL-012                              | - #16 (hacia Comedor america)  <br>- #7 (hacia Comedor Los Pibes)  <br>- #18 (hacia Comedor america)  <br>- #20 (hacia Hogar Santa Rita) |
| **Donante**       | juana     | donante      | ABC-123<br>DEF-456<br>JKL-012                                         | - #3 (hacia Comedor america)  <br>- #17 (hacia Comedor Los Pibes)  <br>- #19 (hacia Hogar Santa Rita)                                    |
| **Beneficiario**  | comedorA  | beneficiario | ABC-123 (Floresta -> Villa Luro)<br>GHI-789 (Mataderos -> Villa Luro) | - #3 (Manzanas) y #16 (Frazadas térmicas, Sábanas)<br>- #18 (Camperas impermeables)                                                      |
| **Beneficiario**  | comedorP  | beneficiario | DEF-456 (Villa Crespo -> Caballito)                                   | - #7 (Arroz largo fino) y #17 (Leche larga vida, Aceite)                                                                                 |
| **Beneficiario**  | santarita | beneficiario | JKL-012 (Palermo -> Barrio Norte)                                     | - #19 (Pañales infantiles) y #20 (Lavandina, Detergente)                                                                                 |

El usuario y la clave del administrador salen de `ADMIN_USUARIO` y `ADMIN_PASSWORD` en `deploy/env/bff.env`; si no están definidas, se usa `admin` / `admin`.

---
# Manual de pruebas

>[!important]
>Como la app ya no está desplegada en la nube, las url's linkeadas ya no son accesibles. 

Cada caso indica la pantalla del enunciado, los pasos y el resultado esperado.
### Persona No Autenticada

| Pantalla                 | Pasos                                                                                                               | Resultado esperado                                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Landing pública (1)**  | Abrir http://158.23.24.25/ sin sesión                                                                               | Se ve la landing.                                                                                                |
| **Mapa de entregas (2)** | Desde la [landing](http://158.23.24.25/), hacer click en "*Ver entregas*" del navbar, y hacer click en un marcador. | El mapa muestra las entidades que recibieron donaciones. El marcador abre el detalle con los datos de la entrega |
| **Registro (3)**         | Hacer click en ["Registrarse"](http://158.23.24.25/perfil/donante-humana) y completar los datos.                    | Se crea la cuenta, la sesión queda iniciada y redirige al home del perfil elegido.                               |
| **Login inválido (4)**   | En [/login](http://158.23.24.25/login), usuario `juan` y clave `mala`                                               | Vuelve al login con mensaje de error; no ingresa                                                                 |
| **Login válido (4)**     | En [/login](http://158.23.24.25/login), ingresar con cualquier usuario de la tabla                                  | Redirige al home y la barra muestra las opciones del rol                                                         |
| **Perfil**               | Clic en `@usuario` → "Cambiar contraseña"                                                                           | Se cambia la contraseña y el nuevo valor sirve para ingresar.                                                    |
| **Cerrar sesión**        | Clic en "*Cerrar sesión*" y luego abrir [donante/donaciones](http://158.23.24.25/donante/donaciones)                | Pide login de nuevo                                                                                              |
### Administrador (`admin`)

| Pantalla                          | Pasos                                                                                  | Resultado esperado                                                                                                                |
| --------------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Registrar donación (13)**       | *Donaciones* → "+ *Registrar entrega*": buscar al donante, cargar los bienes y guardar | La donación aparece en `/donaciones` como pendiente                                                                               |
| **Marcar como vencida (14)**      | En *Donaciones*, filtrar por vencimiento y marcar una donación como vencida            | El estado cambia a "Vencida" y deja de ser asignable                                                                              |
| **Asignar beneficiaria (15)**     | *Asignaciones* → abrir una donación → ver el ranking → confirmar un candidato          | Se ven los candidatos ordenados por posición, con las necesidades que cubre cada uno; al confirmar, la donación pasa a "Asignada" |
| **Camiones: alta (16)**           | *Camiones* → "+ Registrar Camión": patente, carga, volumen y altura; guardar           | El camión aparece en `/camiones`                                                                                                  |
| **Camiones: edición y baja (16)** | Editar el camión creado (ícono del lápiz) y luego eliminarlo (ícono del tacho).        | Se ven los cambios; tras eliminar ya no figura                                                                                    |
| **Importar CSV (17)**             | *Importar*: subir un CSV de donantes                                                   | Se ve el progreso de la tarea y luego el resultado con filas importadas y rechazadas                                              |
| **CSV inválido**                  | Subir un archivo que no sea CSV o con columnas faltantes                               | La tarea informa los errores; la aplicación sigue funcionando.                                                                    |
### Persona donante

| **Pantalla**           | Pasos                                                                          | Resultado esperado                                                                   |
| ---------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| **Mis donaciones (5)** | *Mis Donaciones*: filtrar por estado, por categoría y por subcategorías        | Se ven las donaciones del donante logueado con el filtro aplicado.                   |
| **Beneficiarias (6)**  | *Entidades beneficiarias* -> abrir una                                         | Se ve el listado y el detalle de la entidadad seleccionada junto con sus necesidades |
| **Seguimiento (7)**    | *Seguimiento*                                                                  | Mapa con la ubicación de los camiones que transportan las donaciones del donante.    |
| **Aislamiento**        | Comparar las donaciones de `juan` y `juana`, o de un nuevo donante registrado. | Cada uno ve solo las suyas                                                           |
### Beneficiario

| **Pantalla**                 | Pasos                                                                                  | Resultado esperado                                                                                                                                                                                         |
| ---------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Necesidades (8)**          | *Mis Necesidades* → "*+ Nueva necesidad*": categoría, subcategoría y cantidad; guardar | La necesidad aparece en el listado de *Mis Necesidades*                                                                                                                                                    |
| **Donaciones asignadas (9)** | *Mis Donaciones* → abrir una                                                           | Se ven el estado de cada donación asignada y su detalle.                                                                                                                                                   |
| **Confirmar recepción (10)** | *Recepciones* → confirmar una entrega con foto                                         | Vuelve a *Recepciones*, la entrega ya no figura y la donación pasa a "Entregada" en *Mis Donaciones*“. Cada entrega muestra las donaciones que incluye; solo aparecen las dirigidas a la entidad logueada. |
| **Notificaciones (11)**      | *Historial*                                                                            | Se listan los avisos de asignación y de confirmación de entrega                                                                                                                                            |
| **Seguimiento (12)**         | *Seguimiento*                                                                          | Mapa con los camiones que traen sus entregas                                                                                                                                                               |
