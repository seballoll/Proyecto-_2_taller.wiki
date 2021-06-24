# **Documentación del proyecto**

## *Introducción*

#### A los ingenieros Sebastián Chen y Abraham Venegas se les encomendó la creación de una aplicación prueba de concepto que permita comprobar las capacidades de un producto. Mientras desarollábamos dicha aplicación, la empresa para la que trabajamos decidió que sería conveniente realizar otra aplicación similar. Las pruebas a realizar tienen el propósito de evaluar el desempeño en escenarios en que la cantidad de elementos en pantalla es mayor, y no saben si esto puede tener un efecto significativo sobre el desempeño en comparación a otros computadores similares.

#### Por lo que los ingenieros deciden hacer un juego llamado 立竜の物語 (Ritsuryu no monogatari) que significa "La historia del dragón ascendente" que trata de la historia del camino del ninja del espíritu dragón que está en la travesía para cumplir su misión ninja, por lo que tiene que superar tres pruebas muy similares, pero que van aumentando la dificultad. Cada reto consiste en el ninja encerrado en un cubo invisible en el que aparecen shurikens que empiezan a rebotar de manera totalmente aleatoria, el ninja debe vitar que lo golpeen durante un minuto, si un shuriken lo golpea pierde una vida y si lo golpean tres vidas muere, la cantidad de shurikens aumenta en cada reto, por lo que debe esforzarse aún más, al final, se da cuenta de su desempeño con respecto a otros ninjas.

## *Secciones de código*

#### Las partes del código más importantes o destacables del proyecto son bastantes, porque muchas veces no funcionan unas sin los otras, entonces empezando por el código para la pantalla principal, se decidió usar una función para cada nivel donde primero se llama los argumentos que se necesitan para la pantalla y luego un loop donde de carga el juego, entonces cargamos los puntos, el texto, la música y el fondo de pantalla, dentro del loop colocamos los objetos que se ven en pantalla además de agregar una función para que se cierre el juego si se presiona la tecla esc (esta tecla funciona para volver al menú principal en todos los niveles) 
 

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

#### La estructura de los loops son prácticamente iguales para todos los niveles, hay revisiones constantes para revisar donde está cada proyectil en el momento y revisar si está en un borde de la pantalla de ser el caso se le da un movimiento aleatorio además de reproducir el sonido de rebote, al iniciar un nivel se cargan los argumentos como el nombre del jugador, la música del nivel, además de llamar a la función que genera la cantidad de proyectiles por nivel, carga los textos, entre otras.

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

#### De la misma forma todas las pantallas se llaman con una función que tiene la misma estructura:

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


#### Para el leaderboard o tablero de puntuaciones se lee el documento txt de puntuaciones, y utilizando varias funciones para separar cada jugador y su puntaje acomodamos por puntaje de mayor a menor y en la pantalla agregamos una etiqueta con las 7 puntuaciones más altas ya ordenadas.
Formato en el que se guarda la info en el txt:
```
        format = usertext + "/" + str(score)
        info = "[" + format + "]"
```
[jugador/puntos]

#### Para el movimiento del ninja utilizamos las teclas "w", "a", "s" y "d", arriba, izquierda, abajo y derecha respectivamente, y el ninja tiene una velocidad fija, al combinar dos teclas puede moverse de forma diagonal y si presiona teclas contrarias cancela el movimiento, y en la misma función se limitan los bordes de la pantalla para que no se salga del marco.

```
def ninja_movement(keysmovement, ninja):
   if keysmovement[pygame.K_w] and ninja.y - 5 > 0:  # going up when u press W
       ninja.y -= 5
   if keysmovement[pygame.K_s] and ninja.y + 5 + 50 < 700:  # going down when u press D
       ninja.y += 5
   if keysmovement[pygame.K_a] and ninja.x - 5 > 0:  # going left when u press A
       ninja.x -= 5
   if keysmovement[pygame.K_d] and ninja.x + 50 < 700:  # going right when u press D
       ninja.x += 5
```

#### Para mover los shurikens por la pantalla es un poco más sencillo ya que no requiere eventos de teclado, por lo que se decidió usar el propio loop del juego para revisar la localización de cada shuriken, así que los objetos van dentro de una lista, se revisa uno por uno utilizando un for. Al estar en contacto con un borde cada shuriken rebota en dirección aleatoria según el borde y reproduce un sonido. Además, aprovechando las comparaciones se agrego la revisión si esta en contacto con el ninja y le baja vida de ser así.

```
for x in amount_shuriken:
   rect = x.get_recta()

   # it changes the speed of the  shuriken
   if rect.left <= 0:  # if it's on the left border it changes the direction to the right
       x.speed = [Shuriken.bounce_positive(Shuriken), Shuriken.bounce_random(Shuriken)]
       pygame.mixer.music.play(0)  # if it hits the border, plays the sound
   if rect.right >= 750:  # if it's on the right border it changes the direction to the left
       pygame.mixer.music.play(0)
       x.speed = [Shuriken.bounce_negative(Shuriken), Shuriken.bounce_random(Shuriken)]

   if rect.top <= 0:   # if it's on the top border it changes the direction to the bottom
       pygame.mixer.music.play(0)
       x.speed = [Shuriken.bounce_random(Shuriken), Shuriken.bounce_positive(Shuriken)]

   if rect.bottom >= 700:   # if it's on the bottom border it changes the direction to the top
       pygame.mixer.music.play(0)
       x.speed = [Shuriken.bounce_random(Shuriken), Shuriken.bounce_negative(Shuriken)]
   if ninja.left <= rect.right <= ninja.right and ninja.left <= rect.left <= ninja.right: # for a shuriken hitting the ninja
       del x
       NINJA_HEALTH -=1
```
## *Resultados*

#### Se determinó un tamaño de 700x700 pixeles, además se utilizó una imagen distinta para cada pantalla, además de un tema musical acorde para cada situación, en cada nivel es distinto aumentando la intensidad conforme progresa la dificultad y también se añadieron sonidos a los shurikens, y un tema de fondo para la pantalla principal. Además se asignaron unas imagen para los shurikens y una para el ninja.

![main](https://user-images.githubusercontent.com/85382606/123206023-295c2200-d478-11eb-97f0-a3cb09aedebb.jpeg)
Figura 1: pantalla principal del juego

![level1](https://user-images.githubusercontent.com/85382606/123206794-899f9380-d479-11eb-8658-07a9b913f1e6.jpeg)
Figura 2: pantalla del primer nivel

![level2](https://user-images.githubusercontent.com/85382606/123206822-97edaf80-d479-11eb-8a77-0f525aa75419.jpeg)
Figura 3: pantalla del segundo nivel

![level3](https://user-images.githubusercontent.com/85382606/123206831-9a500980-d479-11eb-80ac-86e9dd8720f3.jpeg)
Figura 4: pantalla del tercer nivel

![about](https://user-images.githubusercontent.com/85382606/123206837-9cb26380-d479-11eb-815e-df0ae6def6f7.jpeg)
Figura 5: pantalla d información

![instructions](https://user-images.githubusercontent.com/85382606/123206839-9de39080-d479-11eb-8ea7-5ada7372a261.jpeg)
Figura 6: pantalla de las instrucciones

![leaderboard](https://user-images.githubusercontent.com/85382606/123206841-9f14bd80-d479-11eb-82b2-6dd0fcf80103.jpeg)
Figura 7: pantalla de tabla de puntuaciones

## *Conclusiones*

* Se aplicó el concepto de clases para ahorrar espacio de código y mejorar la lectura del mismo.
* Se logró utilizar la herramienta de Quicksort con eficacia al igual que en la tarea 4 de taller.
* Se utilizó Pygame y varias librerías para lograr un resultado más fluido y realista a un juego verdadero.
* Se logró cumplir con la mayoría de requerimientos solicitados en el machote del proyecto.
* Se desarrolló la mayoría de conceptos obtenidos en el curso para la creación del juego.

## *Recomendaciones*

* Se recomienda brindar documentación interna para facilitar la lectura del código.
* Se recomienda investigar funciones nuevas para facilitar el código y mejorar el rendimiento.  
