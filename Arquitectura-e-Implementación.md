## Lenguaje de programación
En este caso utilizamos C# dado que pertenece a un ecosistema de desarrollo altamente orientado a las API. Por esto, considerando que es una gran prioridad para el equipo tener la capacidad de dominar a largo plazo estas habilidades, nuestra elección fue la mencionada.
## Frameworks/Toolkits
ASP.NET Core fue la elección para trabajar, por un argumento muy similar al punto anterior, ya que es de las plataformas más comunes que un arquitecto debe conocer para el desarrollo web. Además, esto trae como implicación la alta mantenibilidad del código, además de su escalabilidad con herramientas nativas.
## Tecnología
Conectando nuevamente con el punto anterior, con el fin de que el API no funciona únicamente de forma local, esta fue alojada por medio de Azure.
## Estándares de programación
Para este caso utilizamos el patrón de diseño “Adapter”, orientado a, tal y como su nombre indica, generar conjuntos de datos útiles para cierta funcionalidad a partir de las entradas. Esto se observa principalmente en la adaptación para la IA y el endpoint externo.
## Organización/layout de los proyectos de código
La estructura es monolítica.
## Los argumentos que recibe y responder el API
Se realiza una llamada de tipo GET, con tres keys relacionados a la comida y a su tipo (plato principal, postre, bebida) y el endpoint deseado, con el fin de obtener las otras dos recomendaciones (más información en la sección de uso). 
##Diagramas de C4 (Niveles 1-3)

