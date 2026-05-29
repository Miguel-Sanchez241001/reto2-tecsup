# Reto JS — La Cafetería Asíncrona

Solución del reto **La Cafetería Asíncrona**, usando JavaScript puro, Promesas, `setTimeout`, `async/await` y manejo de errores con `try/catch`.

## Archivos incluidos

- `index.js`: solución completa y anotada del reto.
- `README.md`: instrucciones para ejecutar el proyecto.

## Requisitos

Tener instalado Node.js.

Para validar la instalación:

```bash
node -v
```

## Cómo ejecutar

Desde la carpeta del proyecto, ejecutar:

```bash
node index.js
```

## Qué hace el programa

El programa simula el flujo de una cafetería:

1. Recibe un pedido.
2. Valida que el producto exista en el menú.
3. Espera 3 segundos para simular la recepción del pedido.
4. Espera otros 3 segundos para simular la preparación del café.
5. Tiene un 20% de probabilidad de fallar en la preparación por una máquina rota.
6. Muestra el resultado final en consola.

## Productos válidos

```js
const menu = ["espresso", "cappuccino", "latte", "americano"];
```

## Ejemplo exitoso

```txt
✅ Entregado: ☕ Café listo: latte
```

## Ejemplo con producto inválido

Si se cambia el producto por `mocha`, el resultado esperado es:

```txt
❌ Error: No tenemos mocha en el menú
```

## Ejemplo de falla aleatoria

Como la máquina puede fallar con 20% de probabilidad, a veces puede aparecer:

```txt
❌ Error: La máquina está rota, no se pudo preparar el café
```

## Nota

La función `procesarPedido` usa `async/await` y `try/catch`, sin `.then()` dentro de la orquestación principal, cumpliendo con las reglas del reto.
