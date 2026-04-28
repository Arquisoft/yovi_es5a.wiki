En este apartado vamos a poner todas las decisiones que hemos tomado para la elaboración del proyecto.


# Users.

### Arquitectura general.
* users-service -> capa de entrada.
* services/* -> capa de lógica de negocio
* repositories/* -> capa de acceso a datos
* xDb.js -> capa de persistencia

Hemos decidido usar patrones para este modulo.

* Patrón repository : encapsulan el acceso a la base de datos y exponen métodos para ser usados. Resultado -> Desacopla lógica de servicios del SQL permitiendo sustituir la implementación de datos si se quisiera.
* Patrón Singleton : lo encontramos en db, clase que mantiene una conexión dbConnection, y en sessionStore, que usa un Map para sesiones. Resultado-> Una única instancia global.
* Patron Fachada : los repositories estan actuando como fachada, podriamos cambiar implementacion en la bd  sin que afectase a los modulos que la usen. Resultado -> Reducir acoplamiento.
* Patron Security: Estamos usando tokens para las sesiones de los usuarios. Resultado -> Mejora la seguridad de las sesiones.

# webApp



# Gamey



