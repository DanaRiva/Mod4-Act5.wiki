# Objetivos
Realice un programa en python, para que en su raspberry pueda jugar en una animación de 800x600 pixeles, donde el objeto a animar se desplaza a lo largo y ancho de la pantalla de juego. Deberá cambiar el objeto de animación, es decir, no usar la imagen chimp y sustituirla por otra de 54x79 pixeles. Además debe cambiar los efectos sonoros del juego. Deberá agregar un icono en el escritorio para su acceso usando un script.

# Desarrollo de la solución
Primero elegimos las imágenes y los efectos sonoros para reemplazar en el código de ejemplo:

    self.image, self.rect = load_image('mosca2.png', -1)
    whiff_sound = pygame.mixer.Sound('inicial.wav')
    punch_sound = pygame.mixer.Sound('bonk.wav')

Luego de cambiar esta sección, pasamos a generar el movimiento en dos direcciones, o dicho de otra manera generamos un movimiento que haga a la imagen ir no solo de un lado al otro si no que también se mueva de arriba a abajo 

    newpos = self.rect.move((self.movex, 0))
        if (self.rect.left < self.area.left or
            self.rect.right > self.area.right):
            self.movex = -self.movex
            newpos = self.rect.move(self.movex,0)
            self.image = pygame.transform.flip(self.image, 1, 0)
        self.rect = newpos 
        
        newposy = self.rect.move((0, self.movey))
        if (self.rect.top < self.area.top or
            self.rect.bottom > self.area.bottom):
            self.movey = -self.movey
            newposy = self.rect.move(0,self.movey)
        self.rect = newposy
Por medio de esta función indicamos que si la imagen llega al borde de la pantalla ya sea en el plano de x o y se va a voltear la imagen y la velocidad va a cambiar de signo haciendo que su movimiento sea en la dirección contraria, creando un movimiento cambiante en la imagen sin necesidad de implementar una función tipo randit.

# Conclusión
En la actividad pude entender mejor el manejo de imágenes como animaciones usando python, a diferencia del bloque anterior donde lo vimos aplicado usando processing, ver diferentes maneras de realizar tareas similares por medio de diferentes lenguajes de programación es algo interesante de realizar ya que nos permite ver las diferencias entre los métodos utilizados.