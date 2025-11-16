# Diferentes tipos de Scope 
- Scope
  - Scope General
  - Scope Local/Función
  - Scope de Bloque
  - Scope Léxico
  - Scope de Módulo
  - Scope con Var y Let
 ---
 La importancia de entender los diferentes tipos de scope y como pueden afectar el comportamiento de nuestro programa es algo que debemos tener en cuenta.
 Acá tenemos un ejemplo:
 
```javascript

    function test (){
    for(var i = 0; i < 3; i ++{
     console.log(i);
    }
    console.log(i) // funciona debido al comportamiento de var
    }
```
Debido a los distintos comportamientos de nuestras variables y los tipos de scope que manejamos no siempre obtenemos el comportamiento esperado.
```javascript

    function test (){
    
       for(let i = 0; i < 3; i ++{
		     console.log(i);
	    }
	    console.log(i) // ReferenceError: i is not defined
    }
    
```

 









