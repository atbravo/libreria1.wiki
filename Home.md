Descripción del proyecto final desarrollado.


Link del código: https://jsfiddle.net/s8aufy46/


Para este proyecto implemente una caja de cristal en webgl. Para crear la ilusión de un objeto cristalino se hace uso de reflexiones y refracciones calculadas en tiempo real sobre la superficie de la caja. 

En general, todo objeto cristalino permite que la luz pase a través de él y así podemos ver lo que está del otro lado; sin embargo, debido a la diferencia de la densidad del aire con respecto al material del objeto, la velocidad de la luz cambia cuando atraviesa el cristal y se deforma. Es aquí donde ocurre el fenómeno de refracción que se buscó simular. Por otra parte, se debe considerar que una fracción de la luz que incide sobre el objeto no lo atraviesa, sino que se refleja cuando hace contacto con la superficie. De hecho la cantidad de luz que refleja y refracta un objeto es descrita por las ecuaciones de Fresnel (veáse https://en.wikipedia.org/wiki/Fresnel_equations). Así, pues, la implementación presentada hace uso de una versión simplificada del modelo de Fresnel para simular reflexiones y refracciones que a su vez permiten simular un objeto de cristal realista.