# biblioteca-js

Una pequeña biblioteca que proporciona la clase `Empleado` para gestionar información de empleados.

## Instalación

```bash
npm install biblioteca-js
```

## Uso

```js
const Empleado = require('./Empleado.js/Empleado');

// Crear una instancia de Empleado
const empleado = new Empleado('Juan Perez', 5000);

// Mostrar detalles
console.log(empleado.mostrarDetalles());
// "Nombre: Juan Perez, Salario Mensual: $5000"

// Calcular salario anual
console.log(empleado.calcularSalarioAnual());
// 60000
```

## Clase Empleado

### constructor(nombre, salario)
Inicializa una instancia de `Empleado`.
- **nombre** (`string`): Nombre del empleado.
- **salario** (`number`): Salario mensual del empleado en dólares.

### calcularSalarioAnual()
Devuelve el salario anual calculado como `salario * 12`.

### mostrarDetalles()
Devuelve una cadena con el nombre y el salario mensual formateado.

## Licencia

MIT
