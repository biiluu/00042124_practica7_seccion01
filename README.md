# 00042124_practica7_seccion01
¿Cual es la diferencia entre autenticacion y autorizacion?
R//Autenticacion: verifica quien es la persona
Autorizacion: decide a que se puede acceder una vez se haya realizado la autenticacion.

¿Cuál es la función del token JWT en la guía?
-Lo da el backend cuando se autentica y el front lo guarda.
-En cada request a rutas privadas se va a enviar en Authorization: Bearer <token>.
-El middleware del backend lo verifica: si es valido, dejar acceder; si no, te tira 401/403
