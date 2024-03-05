La API proporciona los siguientes endpoints principales:

`/api/user/validate`: Endpoint para validar usuarios.<br>
`/api/user/register`: Endpoint para registrar nuevos usuarios.<br>
`/data`: Endpoint para procesar imágenes utilizando la IA.<br>

## Uso de la API
Para interactuar con la API, realiza solicitudes HTTP a los endpoints mencionados anteriormente utilizando el método adecuado (GET, POST, etc.) y proporcionando los parámetros necesarios.

Ejemplos de JSON que la API podría recibir:
Para el endpoint `/api/user/validate`:

```json
{
  "phone": "123456789",
  "code": "1234"
}
```
Para el endpoint `/api/user/register`:

```json
{
  "email": "usuario@example.com",
  "password": "contraseña",
  "phone": "123456789",
  "nickname": "usuario123"
}
```
Para el endpoint `/data` (procesamiento de imágenes):

```json
{
  "prompt": "¿Qué ves en esta imagen?",
  "image": "BASE64_IMAGEN_AQUÍ"
}
```