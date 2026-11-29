# Tarea · Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · 2.º A DAM · 2026/2027 · Nombre y apellidos: __Salvador Galán Brenes_______

> Completa los apartados. Borra las líneas que empiezan por `>` antes de entregar.
> La guía «PSP_T6_Guia_Alumno_Parking_Publico» explica cada nivel: tenla abierta mientras trabajas.

## Estado de la tarea

| Nivel | Clase | Qué hay que hacer | Hecho |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Ejecutar y observar (no se cambia el código) | ☐ |
| 2 | `Nivel2Synchronized` | TODO 2a-2c | ☐ |
| 3 | `Nivel3Semaforos` | TODO 3a-3g | ☐ |
| 4 | `Nivel4Monitor` | TODO 4a-4c | ☐ |

## Capturas

> Pega la salida final («CIERRE DEL NIVEL») de los niveles 2, 3 y 4 con todas las comprobaciones en OK.

## Respuestas a «Para pensar»

> Haz los cambios que pide cada pregunta en una copia o **deshazlos después**: el código que entregas debe ser el correcto.

### Nivel 1
1. Quita `Util.dormir(5);` de `entrar()` y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?

No falla siempre en las 10 veces, porque sin esa pausa es más difícil que dos coches coincidan justo en medio, pero a veces sí falla. No significa que esté bien: sigue habiendo condición de carrera y el error puede salir en cualquier momento según le dé al sistema operativo por repartir la CPU. 

2. Si cambias `libres--` por `libres = libres - 1`, ¿se arregla algo? ¿Por qué?

No se arregla nada porque son lo mismo, libres-- y libres=libres-1, consiste en los mismo en restarle 1

### Nivel 2
3. `entrar()` devuelve las plazas que quedan en vez de que el coche las lea después con `getLibres()`. ¿Qué podría pasar si las leyera después?

Si el coche llama a getLibres() después, otro hilo podría haber entrado o salido justo antes y getLibres() devolvería un número que ya no es el que había cuando ese coche entró. 

4. Quita `synchronized` solo de `salir()`. ¿Qué comprobación puede fallar ahora?

Puede fallar la comprobación de las plazas libres al cerrar y también la de que cuadre la caja, porque salir() tocaría libres y recaudado sin synchronized y otros hilos podrían ver datos mal o perderse algún pago. 








### Nivel 3
5. Cambia `new Semaphore(PLAZAS, true)` por `new Semaphore(PLAZAS)`. ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?


Ya no entran siempre por orden de llegada, porque el semáforo sin true no es justo. Si hay muchos coches, algún coche podría quedarse esperando más tiempo del debido o colarse otros antes. 

6. Mueve `plazas.release()` fuera del `finally`, justo después de pagar. ¿En qué situación dejaría de funcionar?

Fallaría si pasa algo raro antes de llegar a plazas.release() (por ejemplo una excepción o interrupción), porque al no estar en finally no se devolvería el permiso y se perdería una plaza para siempre. 

7. ¿Qué pasaría si el cajero fuera `new Semaphore(2)`? ¿Y `new Semaphore(0)`?

Con new Semaphore(2) podrían pagar dos coches a la vez en el cajero en vez de uno. Con new Semaphore(0) empieza con 0 permisos, así que el primer coche que intente pagar se quedaría esperando ahí bloqueado. 


### Nivel 4
8. En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?

El que espera plaza está en WAIT (WAITING) porque hace wait() y se queda dormido esperando a que salga alguien. El que está aparcado está en TWAIT (TIMED_WAITING) porque está haciendo dormir(...) el tiempo que dura aparcado. No son el mismo estado porque uno está esperando un aviso (notifyAll()) y el otro solo está esperando a que pase un tiempo fijo. 

9. Cambia `notifyAll()` por `notify()`. Aquí sigue funcionando. ¿En qué tipo de programa dejaría de funcionar?

Dejaría de funcionar en un programa de productor-consumidor (cuando unos hilos esperan a que haya hueco y otros a que haya datos). Si un productor hace notify() y despierta por casualidad a otro productor en vez de a un consumidor, ese hilo vuelve a dormirse y el programa se puede quedar bloqueado. 

10. Cambia el `while` por `if` y ejecuta varias veces. ¿Qué comprobación falla? Explica con una secuencia concreta de coches por qué ocurre.

Falla la comprobación de que nunca hubo más coches que plazas (y las plazas libres al cerrar). Por ejemplo: el parking está lleno (libres = 0) con Coche-1, Coche-2 y Coche-3 dentro, y Coche-4 y Coche-5 esperando en wait(). Sale Coche-1, deja libres = 1 y hace notifyAll(), despertando a los dos. Primero entra Coche-4 y deja libres = 0. Después entra Coche-5: como hay un if en vez de un while, no vuelve a mirar si libres == 0 y entra igual, dejando libres = -1 (4 coches dentro en 3 plazas). 

## Uso de IA

> Solo está permitido el NotebookLM del módulo. Indica si lo has usado y para qué.

Sí, he usado el NotebookLM del módulo para resolver dudas sobre el funcionamiento de synchronized, los semáforos (Semaphore justo y binario) y los monitores con wait() y notifyAll() a partir de la guía.
