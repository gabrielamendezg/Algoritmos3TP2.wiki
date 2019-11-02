# Entregables Para cada entrega se deberá subir lo siguiente al repositorio:

Tiempo total de desarrollo del trabajo práctico: 4 semanas + 2 pre entregas

## **Código fuente de la aplicación completa**
Código de la pruebas, archivos de recursos. Script para compilación y ejecución (Ant o Maven). No se deberá incluir ningún archivo compilado (formato .class) ni tampoco aquellos propios de algún IDE (por ejemplo .idea).

## **Informe:** 
Acorde a lo especificado en este documento (en las primeras entregas se podrá incluir solamente un enlace a Overleaf o a Google Docs en donde confeccionen el informe e incluir el archivo PDF solamente en la entrega final).
[Overleaf](https://es.overleaf.com/3348235125wctxwqqcpkpf)

No se deberá incluir archivos de diagramas UML propios de alguna herramienta. Todos los diagramas deben ser exportados como imágenes de manera tal que sea transparente la herramienta que hayan utilizado para crearlos.

## **Formas de entrega** 
Habrá 4 entregas formales que tendrán una calificación de APROBADO o NO APROBADO en el momento de la entrega. Además se contará con una entrega 0 preliminar. Aquél grupo que acumule 2 no aprobados, quedará automáticamente desaprobado con la consiguiente pérdida de regularidad en la materia de todos los integrantes del grupo. **En cada entrega se deberá incluir el informe actualizado (preferentemente impreso).**

## **Evaluación** 
El día del vencimiento de cada entrega, cada ayudante convocará a los integrantes de su grupo, solicitará el informe correspondiente e iniciará la corrección mediante una entrevista grupal. Es imprescindible la presencia de todos los integrantes del grupo el día de cada corrección. Se evaluará el trabajo grupal y a cada integrante en forma individual. El objetivo de esto es comprender la dinámica de trabajo del equipo y los roles que ha desempeñado cada integrante del grupo. Para que el alumno apruebe el trabajo práctico debe estar aprobado en los dos aspectos: grupal e individual (se revisarán los commits de cada integrante en el repositorio). Dentro de los ítems a chequear el ayudante evaluará aspectos formales (como ser la forma de presentación del informe), aspectos funcionales: que se resuelva el problema planteado y aspectos operativos: que el TP funcione integrado.

Casos de prueba para cada entrega Se sobreentiende que cada entrega consta de las pruebas + el código que hace pasar dichas pruebas). Los alumnos del curso 2 que tengan correctores asignados el martes a la noche tendrán la entrega presencial los días martes. 

## **Entrega 1 (jueves 7 de Noviembre)**

### **Pruebas entidades:** 

- Una Unidad movible se puede mover en todas las direcciones.
- Una Unidad movible no puede moverse a un casillero ocupado. 
- Un Soldado de infantería aliado ataca a una pieza enemiga y se verifica que se resta la vida correspondiente. 
- Un Jinete aliado ataca a una pieza enemiga y se verifica que se resta la vida correspondiente. 
- Una catapulta aliada ataca a una pieza enemiga y se verifica que se resta la vida correspondiente. 
- Un Curandero aliado cura a una pieza aliada y se verifica que se suma la vida correspondiente. 

### **Pruebas tablero:** 

- Se coloca una pieza aliada en un casillero del sector aliado vacío con éxito. 
- Se verifica que no se puede colocar una pieza aliada en un casillero del sector aliado ocupado. 
- Se verifica que no se puede colocar una pieza aliada en un casillero del sector enemigo. 
- Correcta creación e inicialización del tablero. 

### **Pruebas Jugador:** 

- Se verifica que no puede tomar más entidades de lo que sus puntos le permiten. 
- Se verifica que el jugador que se queda sin entidades, es el perdedor.


## **Entrega 2 (jueves 21 de noviembre)** 
### **Pruebas entidades:** 
**Soldado:**

- Se verifica que 3 soldados contiguos pueden moverse al mismo tiempo en la misma dirección con una sola acción. 
- Teniendo 3 soldados contiguos, y un obstáculo (una entidad distinta a los otros dos soldados) obstruyendo a uno de los 3, se verifica que al mover el Batallón, se mueven 2 soldados y uno se queda quieto. 
- (En la situación anterior) Se verifica que el Batallón se disuelve, al quedar separados los 3 soldados. 
- Habiendo 4 soldados contiguos, se verifica que al mover un Batallón se mueven únicamente 3. 

**Jinete:** 
- Un jinete sin aliados en distancia corta y un enemigo en distancia corta, ataca con su espada al enemigo y se verifica que se realiza correctamente el ataque. 
- Un jinete sin aliados en distancia corta y un enemigo en distancia corta y otro enemigo en distancia media, trata de atacar al enemigo en distancia media y se verifica que no se puede realizar el ataque 

## **Entrega 3 (jueves 28 de noviembre)** 

### **Interfaz gráfica inicial básica:** 

- Comienzo del juego y visualización del tablero e interfaz de usuario básica. 
- Modelo del manejo de turnos en el juego. 

## **Entrega 4 - Final: (jueves 5 de diciembre)**

Trabajo Práctico completo funcionando, con interfaz gráfica final, sonidos e informe completo. 

# Pre-entregas: 
(jueves 31 de octubre y 14 de noviembre) Las pre-entregas no son obligatorias, sirve para ir validando el avance así como resolver dudas que surjan durante el desarrollo del trabajo. Es recomendable que los equipos se presenten.
