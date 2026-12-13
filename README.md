# Calculadora de salarios

Aplicación web desarrollada con Angular que permite calcular el pago de un empleado a partir de su salario por hora, las horas trabajadas y las horas extras.

## Funcionalidades

- Registro del nombre del empleado.
- Ingreso del salario por hora.
- Ingreso de las horas trabajadas.
- Ingreso de las horas extras trabajadas.
- Validación de los campos mediante formularios reactivos.
- Cálculo y presentación de:
  - Salario regular.
  - Salario por horas extras.
  - Deducciones.
  - Salario neto.

## Cómo se realizan los cálculos

- **Salario regular:** salario por hora × horas trabajadas.
- **Salario por horas extras:** horas extras × salario por hora × 1.5.
- **Salario total:** salario regular + salario por horas extras.
- **Deducciones:** 10% del salario total.
- **Salario neto:** salario total − deducciones.

## Tecnologías utilizadas

- Angular 17
- Angular Material
- TypeScript
- Formularios reactivos de Angular
- RxJS
- Jasmine y Karma para pruebas

## Requisitos previos

- Node.js
- npm
- Angular CLI

## Instalación y ejecución

1. Clona el repositorio:

```bash
cd "Calculadora de salarios"
```

2. Instala las dependencias:

```bash
npm install
```
3. Inicia la aplicación:

```bash
npm start
```

4. Abre la dirección que indique Angular CLI, normalmente:

```text
http://localhost:4200/
```

## Comandos disponibles

- `npm start`: inicia el servidor de desarrollo.
- `npm run build`: genera una compilación de producción.
- `npm test`: ejecuta las pruebas unitarias.

## Pruebas

Las pruebas se pueden ejecutar con:

```bash
npm test
```