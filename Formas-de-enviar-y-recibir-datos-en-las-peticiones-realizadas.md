Forma | Ubicación en la petición `(Request)` | Acceso en el código | Ejemplo
-- | -- | -- | --
Parámetro - Segmento | Esta ira después del último `/` que se encuentre | `req.param` | `url/api/users/id`
Método de consulta | Después del signo `?` y otros con `&` | `req.query` | `url/api/users?num=124&status=true`
Cuerpo de la petición | JSON el cual es enviado con la petición | `req.body` | `{"name": "Alexander", "age": 22`