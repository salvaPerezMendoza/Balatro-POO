# Balatro — réplica en Java + JavaFX

Reconstrucción del juego de cartas [Balatro](https://store.steampowered.com/app/2379780/Balatro/) desarrollada con **Programación Orientada a Objetos** y **Test-Driven Development**, como trabajo práctico de Algoritmos y Programación III (FIUBA).

El juego completo: mazo, manos de póker, comodines, cartas de tarot, tienda, sistema de puntaje por rondas e interfaz gráfica.

![Menú principal](screenshots/menu.png)
![Partida en curso](screenshots/partida.png)

---

## En números

| | |
|---|---|
| Clases de producción | 84 |
| Clases de test | 15 (79 casos) |
| Líneas de código | ~4.000 producción / ~1.400 test |
| Dependencias del modelo con JavaFX | **0** |

Esa última fila es la decisión de diseño central: **el modelo de dominio no importa ni una sola clase de JavaFX**. Toda la lógica del juego se puede ejercitar desde los tests sin levantar la interfaz, y la vista es reemplazable sin tocar el dominio.

## Decisiones de diseño

**Identificación de jugadas por polimorfismo, no por condicionales.** `Jugada` es una clase abstracta con 10 implementaciones (escalera real, escalera de color, póker, full house, color, escalera, pierna, doble par, par, carta alta). `JugadaManager` las recorre ordenadas de mayor a menor y devuelve la primera que se forma con las cartas seleccionadas — una cadena de responsabilidad que evita el `switch` gigante que este problema suele producir. Cuando ninguna aplica devuelve `JugadaNula`, un *null object* que le ahorra al resto del código chequear por `null`.

**Comodines como Composite + Strategy.** `Comodin` es abstracta y se divide en `ComodinIndividual` y `ComodinCompuesto`, de modo que un comodín compuesto se trata igual que uno simple. Cuándo se dispara cada uno está separado en la interfaz `ActivacionComodin`, con cuatro estrategias intercambiables: al descartar, al jugar una mano, por probabilidad, o siempre. Agregar un comodín nuevo es escribir una clase, no modificar las existentes.

**Tarots sobre el mismo esquema.** `ActivacionTarot` y `ModificablePorTarot` definen por contrato qué puede ser modificado y bajo qué condición, en vez de que el tarot conozca los internos de la carta.

**Errores como excepciones tipadas del dominio.** `CartaNoDisponibleError`, `ManoLlenaError`, `DescartesInsuficientesError`, `SeleccionInvalidaError` y otras: el modelo falla con un tipo que dice qué pasó, y la vista decide cómo mostrarlo.

**Separación en capas.** `modelo` (53 clases) no conoce a nadie; `vistas` (23) y `controllers` (6) dependen del modelo y nunca al revés.

## Autoría

Trabajo grupal de cuatro personas para la materia Algoritmos y Programación III (FIUBA). Participé en el modelo de dominio, la suite de tests y la interfaz en JavaFX.

El repositorio original se subió desde una única cuenta, por lo que **el historial de commits no refleja la autoría individual**: los commits figuran a nombre de quien hizo el push, no de quien escribió el código.

* [Salvador Pérez](https://github.com/salvaPerezMendoza)
* [Francisco Russo](https://github.com/Zokalyx)
* [Brian Conde](https://github.com/0OoBRIANoO0)
* [Atuel Fullana](https://github.com/AtuelFullana)

Correctores: **Santiago Valdez** y **Lucas Aldonate**.

Repositorio original del grupo: [Zokalyx/Balatro](https://github.com/Zokalyx/Balatro).

## Cómo ejecutarlo

El grupo publicó la aplicación empaquetada en la [release v1.0.0 del repositorio original](https://github.com/Zokalyx/Balatro/releases/tag/v1.0.0). Descargá el `.jar` y corrélo en Linux, Windows o Mac:

```bash
java -jar balatro.jar
```

Requiere Java 11 o superior.

## Cómo correr los tests

```bash
mvn test
```

## Documentación

* [Informe del trabajo práctico](informes/Algo3_TP2.pdf)
* [Diagramas UML](diagrams/) — 17 diagramas de clases, secuencia y paquetes en PlantUML
* [Guía de desarrollo](docs/Desarrollo.md)

## Stack

Java 11 · JavaFX 18 · Maven · JUnit 5 · Mockito · JaCoCo

## Licencia

[MIT](LICENSE.md)
