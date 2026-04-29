El objetivo de estas pruebas de usabilidad ha sido evaluar la facilidad de uso de la aplicación “Yovi”.
Las pruebas a excepción del usuario experto, que ha sido realizada en el laboratorio de la asignatura, el resto han sido realizadas desde casa.
Las pruebas han sido hechas en ordenador y en un único navegador

# Selección de Usuarios

Se han seleccionado un total de 5 usuarios.
A uno de los 5 usuarios se le ha comentado por encima el uso de la aplicación y lo que se puede hacer.
A los otros 4 no se les ha explicado nada para ver como se manejan usando la aplicación.
A ningún usuario se le comentará nada más, aunque tengan dudas mientras su prueba.


***


# Pruebas

Para realizar las pruebas hemos estructurado diferentes tareas para ver como se desempeñan en cada una.

* Registrarse / Iniciar Sesión
* Jugar vs Jugador
* Jugar vs bot
* Jugar vs bot Difícil
* Ganar / Perder partida
* Ver historial de partidas propio
* Ver historial de partidas ajeno


Con estas tareas creemos que estamos comprobando toda la funcionalidad principal que nuestra aplicación puede llegar a ofrecer a los usuarios.
Viendo como se desempeñen en las tareas, podremos decidir si hay algo que sea necesario cambiar.


***


# Tabla de Tareas por Usuario.
> Se mide si la ejecución fue inmediata o si hubo un "delay" de escaneo visual.

| Tarea | Usuario 1 | Usuario 2 | Usuario 3 | Usuario 4 | Usuario 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Registrarse / Iniciar Sesión** | Rápido | Rápido | Rápido | Rápido | Rápido |
| **Jugar vs Jugador** | Inmediato | Inmediato | Inmediato | Inmediato | Inmediato |
| **Jugar vs Bot Difícil** | Inmediato | Lento* | Rápido | Inmediato | Rápido |
| **Ganar / Perder partida** | Fluido | Fluido | Duda | Fluido | Duda |
| **Ver su historial (Puntuaciones)** | Inmediato | Lento* | Lento* | Inmediato | Inmediato |
| **Ver historial ajeno** | Inmediato | Inmediato | Inmediato | Inmediato | Inmediato |

> Lento*: No llegó a ser un problema importante pero si creemos que es necesario indicar que se tardo significativamente mas que el resto


***


# Observaciones durante las pruebas.

### Usuario 1
> Este es el usuario al cual ya le hemos dado información previa.

* Al saber ya dónde están las cosas por la explicación previa, no tuvo ninguna dificultad en realizar ninguna de las tareas pedidas. No tuvo problemas. Sugirió que el botón de "Ayuda" debería ser más llamativo si el juego es complejo.

### Usuario 2
* **Configuración **del Bot: Al ser un desplegable (selector de Modo), tardó un segundo extra en darse cuenta de que para cambiar a "Bot" debía interactuar con el menú de "2 jugadores (1vs1)".
* **Puntuaciones**: No es que no lo viera, pero comentó: "Mi vista se clavó en el cuadro blanco del centro; tardé un poco en mirar hacia las esquinas superiores porque el contraste del fondo oscuro hace que los botones de arriba parezcan secundarios".

### Usuario 3
* **Reglas de "Y"**: A pesar de ganar, admitió que al principio solo ponía fichas al azar. Solo entendió la estrategia real cuando, tras dudar, subió a pulsar el botón de **"Ayuda"** (que está al lado de puntuaciones).
* **Navegación**: Le pareció cómodo que el botón de "Cerrar sesión" esté tan a mano, pero se confundió momentáneamente intentando buscar el historial dentro del cuadro de "Configurar partida".

### Usuario 4
* **Input de Tablero**: Intentó poner un número muy alto en "Tamaño del tablero" (ej. 50) para ver qué pasaba. Sugirió que la app debería indicar el rango permitido (ej. 5-15) antes de darle a "Iniciar".
* **Puntuaciones**: Lo encontró rápido. Su única queja fue estética: los botones de arriba están muy pegados al borde de la pantalla en resoluciones grandes, lo que los aleja del "foco" de atención.


### Usuario 5
* Al igual que el usuario 3, tuvo dudas durante la ejecución de la partida, hasta que no pulso el botón de “**Ayuda**”, no acabo de entender que estaba haciendo.


***


# Conclusiones del diseño.

* **Puntuaciones y Ayuda**: Los botones son perfectamente visibles, pero al estar fuera del contenedor principal (el cuadro blanco), sufren de una ligera ceguera de banner. El usuario los encuentra, pero después de escanear el centro.
* **Claridad del Juego**: El botón de "Ayuda" es clave. La prueba demuestra que los usuarios sin guía previa terminan recurriendo a él tarde o temprano para entender la condición de victoria de la "Y".
* **Configuración**: El formulario es limpio y directo. No hubo errores de "no sé qué hacer ahora", lo cual es un éxito de usabilidad para la pantalla de configuración.





