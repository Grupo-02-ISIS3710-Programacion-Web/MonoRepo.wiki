# HU-03: Gestionar información del perfil

**Funcionalidad:** Cuenta de usuario y perfil

**Como** usuario autenticado, **quiero** visualizar y editar mi información de perfil, **para** mantener mis datos actualizados.

---

## Criterios de aceptación (TODO)

* [ ] Dado que estoy en mi perfil, cuando accedo a la página, entonces puedo visualizar mi información personal.
* [ ] Dado que estoy en mi perfil, cuando selecciono editar perfil, entonces se abre un modal con los campos editables.
* [ ] Dado que modifico mi información, cuando guardo los cambios, entonces los datos se actualizan correctamente en la vista.
* [ ] Dado que estoy editando mi perfil, cuando selecciono cancelar, entonces el modal se cierra sin guardar cambios.

---

## Pruebas realizadas

Se implementaron pruebas unitarias utilizando **Jest** y **React Testing Library**, cubriendo los principales escenarios definidos en los criterios de aceptación.

---

## Casos de prueba implementados

###  Visualización de información del usuario

Se verifica que al cargar la página de perfil, se muestran correctamente los datos del usuario como nombre y ubicación.

###  Apertura del modal de edición

Se valida que al hacer clic en el botón de editar perfil, se despliega un modal con los campos editables.

###  Edición y guardado de datos

Se comprueba que al modificar la información del usuario y guardar los cambios, estos se reflejan correctamente en la interfaz.

###  Cancelación de edición

Se verifica que al cancelar la edición, el modal se cierra y no se aplican cambios en la información del perfil.


