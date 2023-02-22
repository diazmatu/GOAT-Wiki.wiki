# Casos de uso

* Busqueda por Torneo | Equipo | Jugador

```plaintext
El usuario busca por nombre empezando con un subfijo, y recibe los resultados de cualquiera de los 3 tipos de busqueda que hay. En caso de no querer solo buscar por alguno de ellos solo, lo hace tildando o destildando filtros
````

* Busqueda por Partido

```plaintext
Si el usuario desea realizar busqueda por equipo, no puede hacer una busqueda por los valores anteriores. Ya que para la busqueda de partidos necesita tener la posibilidad de doble input. Ademas de limitar su cantidad de elementos de respuesta el cual se multiplica exponencialmente.
````

* Exclusividad de busqueda

```plaintext
El usuario solo puede buscar o por los parametros del primer caso de uso o el segundo. Requiere una exclusion mutua de que cuando desea buscar uno no pueda hacerse del otro.
````

* Navegacion por respuestas (componentes)

```plaintext
El usuario quiere poder acceder a cualquiera de los elementos de su respuesta. Sin importar de cual componente sea. Y una vez ingresado en este, ver todos sus datos, y los elementos relacionados con este tambien.
    1. Torneo -> Equipos & Partidos
    2. Equipos -> Torneos & Partidos & Jugadores/as
    3. Jugador/a -> Equipos & Partidos
```

![Use Case](https://github.com/diazmatu/GOAT-Wiki/blob/main/Use%20Cases/Sprint%201.png)