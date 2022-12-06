Descripción del proyecto final desarrollado.


Link del código: https://jsfiddle.net/s8aufy46/


Para este proyecto implemente una caja de cristal en webgl. Para crear la ilusión de un objeto cristalino se hace uso de reflexiones y refracciones calculadas en tiempo real sobre la superficie de la caja.  En el link presentado se puede ver el resultado obtenido junto con 3 formas de interactuar con la escena y cambiar el resultado visual, estas son:

**1. Slider 'indiceRefracción':** Permite cambiar el índice de refracción del material del objeto. Note que cuando establece este valor en 1, el objeto no deforma la luz, pues un índice de refracción 1 indica que el material del objeto simulado tiene la misma densidad que el aire. 

**2. Slider 'reflectividad':** Permite cambiar la proporción de la luz que refleja el cubo. Una reflectividad más baja indica que el objeto permite pasar mayor cantidad de luz, en cambio, una reflectividad más alta indica que una mayor proporción de la luz es reflejada. Esta proporción se sigue de las ecuaciones de Fresnel.

**3. Checkbox 'Espejo':** Permite simular un cubo hecho de espejos, cuando el checkbox está activado, toda la luz que incide sobre el cubo es reflejada, ignorando los sliders anteriores. 

Para lograr esta implementación se creó un skybox que envuelve la escena y representa el ambiente que será reflejado por el cubo, el cual fue situado en el centro. Adicionalmente, el cubo está rotando sobre los ejes X y Z, mientras que la cámara rota sobre el eje Y para que se pueda observar la forma en que el cubo interactúa con la luz desde todos los ángulos. Los cálculos de las reflexiones y refracciones se realizan mediante álgebra lineal básica que se sigue de las leyes de reflexión vistas en Física I y II. Los detalles técnicos se pueden consultar en los links de referencia al final, por ahora se introduce una pequeña explicación teoría del efecto que se quería lograr:

En general, todo objeto cristalino permite que la luz pase a través de él y así podemos ver lo que está del otro lado; sin embargo, debido a la diferencia de la densidad del aire con respecto al material del objeto, la velocidad de la luz cambia cuando atraviesa el cristal y se deforma. Es aquí donde ocurre el fenómeno de refracción que se buscó simular. Por otra parte, se debe considerar que una fracción de la luz que incide sobre el objeto no lo atraviesa, sino que se refleja cuando hace contacto con la superficie (por eso podemos ver nuestro reflejo cuando nos acercamos a una ventana transparente). De hecho la cantidad de luz que refleja y refracta un objeto es descrita por las ecuaciones de Fresnel y podemos utilizarlas para obtener un modelo realista de una caja de cristal, veáse https://en.wikipedia.org/wiki/Fresnel_equations. Así, pues, la implementación presentada hace uso de una versión simplificada del modelo de Fresnel para simular reflexiones y refracciones que a su vez permiten simular un objeto de cristal realista.

**Referencias de implementación:**

Fotos del CubeMap  para crear el skybox: https://learnopengl.com/Advanced-OpenGL/Cubemaps

Skybox para el ambiente: https://webglfundamentals.org/webgl/lessons/webgl-skybox.html

Environment map para las reflexiones básicas: https://webglfundamentals.org/webgl/lessons/webgl-environment-maps.html

Guía teoría sobre refracciones (incluye implementación en ThreeJs que se adaptó para usarse sin la librería): https://tympanus.net/codrops/2019/10/29/real-time-multiside-refraction-in-three-steps/


