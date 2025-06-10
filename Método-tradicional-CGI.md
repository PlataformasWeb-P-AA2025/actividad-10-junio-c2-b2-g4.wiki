# Hello.py
## ¿Qué intenta hacer?
En resumen, este script CGI en Python responde a una solicitud web generando dinámicamente una página HTML. Permite personalizar el saludo al usuario en función del valor enviado a través del formulario y demuestra cómo los scripts CGI administran la entrada del usuario para generar contenido web dinámico.

```python
#!/usr/bin/env python3
# -- coding: utf-8 --

import cgi

# Establece el encabezado para indicar que se trata de contenido HTML
print("Content-Type: text/html; charset=UTF-8")  # Especificar UTF-8
print()  # Salto de línea necesario

# Obtención de parámetros a través de CGI (opcional)
form = cgi.FieldStorage()
name = form.getvalue('name', 'Invitado')  # Si no se pasa el parámetro 'name', usa 'Invitado'

# Imprimir el contenido HTML
print(f"""
<html>
<head><title>Ejemplo CGI</title></head>
<body>
    <h1>¡Hola, {name}!</h1>
    <p>Este es un ejemplo básico de un script CGI en Python.</p>
    <form method="GET" action="hello.py">
        <label for="name">Escribe tu nombre: </label>
        <input type="text" id="name" name="name">
        <input type="submit" value="Enviar">
    </form>
</body>
</html>
""")
```

![Imagen de WhatsApp 2025-06-10 a las 09 18 11_02908cc5](https://github.com/user-attachments/assets/0901be64-f9a7-499a-8224-3100c7bece90)
