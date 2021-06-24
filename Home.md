**Documentación del proyecto**
======================================================================================================================================
*Introducción*
***


*Secciones de código*
***
Las partes del código más importantes o destacables del proyecto son bastantes, porque muchas veces no funcionan unas sin los otras, entonces empezando por el código para la pantalla principal, se decidió usar una función para cada nivel donde primero se llama los argumentos que se necesitan para la pantalla y luego un loop donde de carga el juego, entonces cargamos los puntos, el texto, la música y el fondo de pantalla, dentro del loop colocamos los objetos que se ven en pantalla además de agregar una función para que se cierre el juego si se presiona la tecla esc (esta tecla funciona para volver al menú principal en todos los niveles) 
 

(pantalla principal)
```
def mainscreen():
   # initial values
   clickbutton = False  # variable to select the other screens
   play_bgm()  # for the music
   active = False  # variable to validate when u click
   usertext = ''   # variable to save the name
   bg1 = pygame.image.load("background images/dojo.jpg")  # mainscreen's background photo
```

La estructura de los loops son prácticamente iguales para todos los niveles, hay revisiones constantes para revisar donde está cada proyectil en el momento y revisar si está en un borde de la pantalla de ser el caso se le da un movimiento aleatorio además de reproducir el sonido de rebote, al iniciar un nivel se cargan los argumentos como el nombre del jugador, la música del nivel, además de llamar a la función que genera la cantidad de proyectiles por nivel, carga los textos, entre otras.

(función para crear elementos en la pantalla)
```
def drawscreen(ninja, NINJA_HEALTH, usertext, currenttime, level):
   background_image = backgroun_image(level)  # background photo
   PRINCIPALSCREEN1.blit(background_image.choose_level(), (0, 0))
   ninja_health = fontofhp.render("LIFE:" + str(NINJA_HEALTH), 1, (232, 54, 0))
   usertext = fontofhp.render("NAME:" + str(usertext), 1, (232, 54, 0))
   scoretext = fontofhp.render("SCORE:" + str(score), 1, (232, 54, 0))
   currenttime1 = fontofhp.render("TIME:" + str(currenttime), 1, (232, 54, 0))
```

De la misma forma todas las pantallas se llaman con una función que tiene la misma estructura:

(estructura para cargar los datos de cada nivel)
```
def screenlevel1(usertext,score1):
   # calls global values
   global  NINJA_HEALTH, Ninja_image, do_shuriken, score
   do_shuriken = True
   score = 0  # score of the level
   ninja = pygame.Rect(225, 600, 50, 50)  # rectangle to manipulate the ninja
   play_music(1)  # to play the first song
   NINJA_HEALTH = 3  # HP of the player
   pygame.display.set_caption('Level 1')  # title
   currenttime = 0  # for the timer in the screen
   timer = 0  # initial values
   running = True
```


Para el leaderboard o tablero de puntuaciones se lee el documento txt de puntuaciones, y utilizando varias funciones para separar cada jugador y su puntaje acomodamos por puntaje de mayor a menor y en la pantalla agregamos una etiqueta con las 7 puntuaciones más altas ya ordenadas.
Formato en el que se guarda la info en el txt:
```
        format = usertext + "/" + str(score)
        info = "[" + format + "]"
```
[jugador/puntos]



*Resultados*
***
![main](https://user-images.githubusercontent.com/85382606/123206023-295c2200-d478-11eb-97f0-a3cb09aedebb.jpeg)


![level1](https://user-images.githubusercontent.com/85382606/123206794-899f9380-d479-11eb-8658-07a9b913f1e6.jpeg)


![level2](https://user-images.githubusercontent.com/85382606/123206822-97edaf80-d479-11eb-8a77-0f525aa75419.jpeg)


![level3](https://user-images.githubusercontent.com/85382606/123206831-9a500980-d479-11eb-80ac-86e9dd8720f3.jpeg)


![about](https://user-images.githubusercontent.com/85382606/123206837-9cb26380-d479-11eb-815e-df0ae6def6f7.jpeg)


![instructions](https://user-images.githubusercontent.com/85382606/123206839-9de39080-d479-11eb-8ea7-5ada7372a261.jpeg)


![leaderboard](https://user-images.githubusercontent.com/85382606/123206841-9f14bd80-d479-11eb-82b2-6dd0fcf80103.jpeg)


*Conclusiones*
 ***

* Se aplicó el concepto de clases para ahorrar espacio de código y mejorar la lectura del mismo.
* Se logró utilizar la herramienta de Quicksort con eficacia al igual que en la tarea 4 de taller.
* Se utilizó Pygame y varias librerías para lograr un resultado más fluido y realista a un juego verdadero.
* Se logró cumplir con la mayoría de requerimientos solicitados en el machote del proyecto.
* Se desarrolló la mayoría de conceptos obtenidos en el curso para la creación del juego.

*Recomendaciones*
***

* Se recomienda brindar documentación interna para facilitar la lectura del código.
* Se recomienda investigar funciones nuevas para facilitar el código y mejorar el rendimiento.
* Se recomienda  


