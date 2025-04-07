# **Historia 1: Agregar vehículo**

Como usuario, quiero poder registrar un vehículo nuevo, para que quede almacenado en la lista.

### Criterios de aceptación:

* Todos los campos requeridos deben ser completados.

* Al guardar, debe aparecer en la tabla.

### Criterios de rechazo:

* Si falta un campo, no se debe guardar.

* Si el año es menor a 1900 o el precio es negativo, se debe rechazar.

# Historia 2: Limpiar formulario

Como usuario, quiero limpiar rápidamente los campos del formulario, para evitar ingresar datos erróneos.

### Criterios de aceptación:

* Al hacer clic en "Limpiar", todos los campos deben quedar vacíos.

### Criterios de rechazo:

* Si no hay datos, no debe causar error.

# Historia 3: Editar vehículo

Como usuario, quiero editar un vehículo existente, para actualizar información incorrecta.

### Criterios de aceptación:

* Al hacer clic en "Editar", los datos deben llenarse en el formulario.

* Al actualizar, debe reemplazar al vehículo anterior.

### Criterios de rechazo:

* Si el vehículo no existe, no se debe ejecutar nada.

# Historia 4: Eliminar vehículo

Como usuario, quiero eliminar un vehículo registrado, para mantener la lista actualizada.

### Criterios de aceptación:

* Al hacer clic en "Eliminar", el vehículo desaparece de la tabla.

### Criterios de rechazo:

* Si el vehículo ya no existe, no se debe lanzar error.

# Historia 5: Validación de formulario

Como usuario, quiero que el sistema me avise si un campo es inválido, para no guardar información incorrecta.

### Criterios de aceptación:

* El formulario debe requerir todos los campos.

### Criterios de rechazo:

* Si algún campo está vacío o con datos inválidos, el formulario no debe enviarse.