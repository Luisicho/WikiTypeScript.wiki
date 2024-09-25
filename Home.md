# Wiki para mi curso de Typescript
## Todo lo básico
### Antes de comenzar
La información de este curso solamente incluye lo que mi curso me proporcionó, estaré subiendo información para hacer una wiki que me ayude a recordar lo básico de typescript

### ¿Que es typescript?
Es un lenguaje y compilador que ayuda a que el código en Javascript sea correcto sintácticamente, agregando tipos. Es una herramienta para crear mejor código.

![Typescript1](https://i.imgur.com/9ag5z5f.png)

Existen algunas características importantes de typescript las cuales son
* No se puede ejecutar en el buscador
* Es un lenguaje por encima de Javascript
* Todo se compila y termina siendo código Javascript

## Types

## Core Types
En Typescript existen tipos principales los cuales son los siguientes

### Number
Son todos los números entre enteros y decimales
```js
let example: number = 1; //entero
let example2: number = -10; //negativos
let example3: number = 5.5; //decimal
```
### String
Son todos los textos
```js
let example: string = "Hola Mundo"; // String
```
### Boolean
Es una variable con dos valores verdadero o falso
```js
let example: boolean = true; // Boolean
```
### Object
Cualquier objeto de Javascript
```js
let example: {age:number;} = {age:30}; // Objecto
```
### Array
Cualquier arreglo de objetos, numeros, cualquier tipo en typescript
```js
let example: any[] = [1,"Hola",-10]; // Array
```
### Tupla
Solo existe en Typescript es un array con llaves de identificación
```js
let example: [number,string] = [1,"Hola"]; // tupla
```
### Enum
Automáticamente enumera una constante global para identificadores
```js
// The same in the top and bottom
// const ADMIN = 0;
// const READ_ONLY = 1;
// const AUTOR = 2;

enum Role {ADMIN, READ_ONLY, AUTOR}; // enum
```
### Any
Es cualquier objeto, básicamente dejando libre el tipado de TypeScript
```js
let numero: any = 1; // any
numero = "Hola";
```
### Union
Es una condicion que permite asignar una variable 2 o más tipados diferentes
```js
let numero: number | string = 1; // union
numero = "Hola";
```
### Literal
Es un tipado que se utiliza para especificar literalmente el valor que puede tener un objeto o variable
```js
const literal:2.8 = 2.8;
const humano: {genero: "masculino" | "femenino";}= {genero: "masculino",}
```
### Alias
Es un tipado que sirve para guardar varios tipados y reproducirlos en variables o en otros tipados, en el puedes crear tus _propios tipados_
```js
type Combinable = number | string;
let combina: Combinable = 0;
combina = "Hola"

type User = { name: string; age: number };
function greet(user: User) {
  console.log('Hola soy ' + user.name);
}
function isOlder(user: User, checkAge: number) {
  return checkAge > user.age;
}
```
## Funciones
Existen varios tipos de tipados exclusivos para funciones, esto permite que una función retorne un dato especifico los cuales son las siguientes
### Void
Esta es un tipado de función que no retorna nada, únicamente ejecuta el código dentro de la función
```js
function add(n1: number, n2:number): void{
  console.log(n1 + n2);
}
```
### Funtion
Esta es un tipado de función, bien utilizado puede 
```js
function HolaMundo(): void {
    console.log("Hola Mundo");
}

let copyHello: Function;
copyHello = HolaMundo;
copyHello();
///////////////////////////////////////////////////////
function HolaMundo(): void {
    console.log("Hola Mundo");
}
function sumar(n1: number, n2: number){
    return n1 + n2;
}

let sumatoria: (a: number, b: number) => number;
sumatoria = sumar;    // Correcto
sumatoria = HolaMundo // Error
```
### Callback
Esta es un tipado de función que se utiliza para especificar dentro de una funcion el retorno de la misma
```js
function printSuma(n1: number, n2: number, imprimir: (num: number) => void) {
  const resultado = n1 + n2;
  imprimir(resultado);
}
printSuma(1, 2, (numero) => {
    console.log(numero)
})
```