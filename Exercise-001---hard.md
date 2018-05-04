# Componentes a usar

- [paper-card](https://www.webcomponents.org/element/PolymerElements/paper-card)
- [iron-ajax](https://www.webcomponents.org/element/PolymerElements/iron-ajax)
- [paper-button](https://www.webcomponents.org/element/PolymerElements/paper-button)
- [paper-input](https://www.webcomponents.org/element/PolymerElements/paper-input)
- [iron-collapse](https://www.webcomponents.org/element/PolymerElements/iron-collapse)

# API a utilizar fue la misma de la clase pasada
http://demo6292426.mockable.io/c-properties

# Funcionalidades esperadas
1. Consumo de API con iron-ajax de forma manual (por medio de un botón)
2. Manejo de computed methods para poder ocultar información dependiendo de cierta condición
3. Manejo de clicks dentro del ejemplo

# Estado inicial del componente

![001](https://github.com/Enrique199413/polymer-2-course/blob/master/001.png)


Es un botón que al momento de darle click va a invocar el servicio que esta en el `iron-ajax` (en nuestra consola de network no deberá de hacer la invocación antes, debe de hacerla hasta que le de click al botón)

Después de darle click deberá mostrar lo siguiente:

![002](https://github.com/Enrique199413/polymer-2-course/blob/master/Lista001.png)

Es una lista que tiene un botón el cual dispara un evento para poder hacer uso del `iron-collapse` y mostrar la descripción del departamento, para que se vea de esta forma:

![003](https://github.com/Enrique199413/polymer-2-course/blob/master/Lista%20Open%20003.png)

# Los datos que se le hace binding son
* precio
* descripcion
* rent
* nombre

# Validaciones importantes a considerar
* Si el `precio` no esta definido entonces no mostrar ese departamento.
* Si el `rent` no esta definido entonces no muestra el campo de renta.