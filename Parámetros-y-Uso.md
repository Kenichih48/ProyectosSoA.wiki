El API con el que interactúa el usuario contiene siempre la misma estructura, pero hay distintos métodos GET dependiendo de lo que este desee obtener con base en su entrada, primero revisemos los parámetros a enviar como keys en el método:
* Id: En este caso hace referencia al endpoint deseado para la respuesta del API, por lo que hay una selección con “0”, “1” y “2”, correspondientes a Data Pull, IA o Endpoint Externo.
* comida: El string de la comida solicitada.
* tipo: El tipo de comida, restringido a “dish”, “drink” y “dessert”, referenciando al tipo de comida del punto anterior.


* GetFullMeal(string Id, string comida, string tipo)
En caso de que se requieran ambas comidas complementarias, (ejemplo, si mi tipo inicial fue “dish”, recibiría un “drink” y un “dessert”). 
* GetDessert(string? Id, string? comida1, string? tipo1, string? comida2, string? tipo2)
En dado caso que solo se requiera el postre, se ingresa una comida que no sea de tipo postre para recibir la recomendación. Se pueden ingresar también dos comidas distintas al postre para recibir la recomendación respectiva.
* GetDish(string? Id, string? comida1, string? tipo1, string? comida2, string? tipo2)
De forma equivalente, recibe un platillo diferente a uno de tipo fuerte para recibir dicha recomendación. Se pueden ingresar también dos comidas distintas al platillo principal para recibir la recomendación respectiva.
* GetDrink(string? Id, string? comida1, string? tipo1, string? comida2, string? tipo2)
Igualmente recibe un platillo que no sea una bebida y retorna la recomendación según la entrada del usuario. Se pueden ingresar también dos comidas distintas a la bebida para recibir la recomendación respectiva.

En todos los casos se retorna un JSON organizado de la siguiente forma:
* data: Los datos de los platillos recomendados según la entrada con formato dish:”fish and chips”.
* status_code: Código del status generado según el procesamiento dado.
* status: Explicación del status obtenido.


Link de la api: [https://myservice.azurewebsites.net](https://myservice.azurewebsites.net)


Ejemplo:

Request:

GetFullMeal()

tipo: dish

comida: steak fajitas

Response:
`
{
  "status_code": 200,
  "status": "success",
  "data": "{"drink":"Soda","dessert":"Key Lime Pie"}"
}
`

Base de datos:

    "dish": "Spaghetti Carbonara",
    "drink": "Lemonade",
    "dessert": "Tiramisu"

      "dish": "Grilled Salmon",
      "drink": "Iced Tea",
      "dessert": "Cheesecake"

      "dish": "Chicken Alfredo",
      "drink": "Orange Juice",
      "dessert": "Chocolate Mousse"

      "dish": "Steak Frites",
      "drink": "Soda",
      "dessert": "Key Lime Pie"

      "dish": "Vegetable Stir-Fry",
      "drink": "Green Tea",
      "dessert": "Fruit Sorbet"
    
      "dish": "Margherita Pizza",
      "drink": "Sparkling Water",
      "dessert": "Gelato"

      "dish": "Beef Tacos",
      "drink": "Margarita",
      "dessert": "Churros"

      "dish": "Sushi",
      "drink": "Sake",
      "dessert": "Mochi Ice Cream"


    "dish": "BBQ Ribs",
    "drink": "Root Beer",
    "dessert": "Apple Pie"

      "dish": "Pasta Primavera",
      "drink": "Iced Coffee",
      "dessert": "Cannoli"



Además de esto, se presentan los códigos de error respectivos para cada situación:

Error 452: Id is empty

Error 453: Comida1 is empty

Error 454: Tipo1 is empty

Error 455: Tipo2 is empty while Comida2 is not

Error 456: Comida2 is empty while Tipo2 is not

Error 512: Requested menu item does not exist

Error 513: Error With OpenAI request

Error 514: Error with External Endpoint request

Error 515: Set with both items does not exist

