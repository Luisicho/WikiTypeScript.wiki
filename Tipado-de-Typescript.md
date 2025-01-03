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
## Funcion Types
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
### Unknown
Esta es un tipado de función que se utiliza para validar un poco una variable desconocida, esta se valida cuando se asigna a otra variable, sin embargo cuando se asigna una constante normalmente no marcará error.
```js
let userI: unknown;
let userN: string;
userI = 5;     //Correcto
userI = "max"; //Correcto
userN = userI; //Error
if (typeof userI === "string"){
    userN = userI; //Correcto
}
```
### Never
Esta es un tipado de función que se utiliza para retornar nada, ni _undefinet_, ni algo _empty_, ni una funcion _void_, detiene todo en el proceso y no realiza nada más que ejecutar lo que se encuentra en ella misma.
```js
function generarEror(message: string, code: number): never{
    throw{ message: message, errorCode: code};    
}
generarEror("Ocurrio error", 500)
```
## Advanced types
### Intersection
Este es un tipado que une tipos de typescript, similares a interface inherencia.
```js
type Combinable = string | number;
type Numeric = number | boolean;
type Universal = Combinable & Numeric;
```
### Type Guards
Es una condición que permite al código especificar el tipo de la variable. Puede validarse de distintas formas como lo son utilizando `typeof` o `in` o `instanceof`
```js
type Combinable = string | number;

function sumatoria(a:Combinable, b:Combinable){
    if(typeof a === 'string' || typeof b === 'string'){
        return a.toString() + b.toString();
    }
    return a + b;
}
```
### Type Casting
Permite especificar el tipo de dato de algún elemento u objeto.
```js
//Angle
const userInput = <HTMLInputElement> document.getElementById('Hola')!;
//Alias
const userInput2 = document.getElementById('Hola')! as HTMLInputElement;
```
### Index type
Permite la libertad de nombrar a las características de un objeto de cualquier forma respetando el tipado especificado.
```js
interface ErrorContainer {
    //username: string = 'luis'
    [key: string]: string;
}
const error: ErrorContainer = {
    message: 'oh noo!',
    // numero: 1 //Error
}
```
### Sobrecarga de Funciones
Permite sobre cargar una función para especificar su retorno o agregar variables nuevas.
```js
type Combinable = string | number;
function sumatoria(a:number, b:number): number;
function sumatoria(a:string, b:string): string;
function sumatoria(a:Combinable, b:Combinable){
    if(typeof a === 'string' || typeof b === 'string'){
        return a.toString() + b.toString();
    }
    return a + b;
}
```
### Optional Chaining
Permite validar si un valor de objeto existe.
```js
const fetchData = {
    id: '1',
    name: 'luis',
}
// Valida si existe job en fetchData
console.log(fetchData?.job?.title);
```
### Nullish
Permite validar si un valor es nulo al asegurarse de eso entonces toma el valor secundario.
```js
const input = undefined;
const data = input ?? "DEFAULT"
//Imprime default
console.log(data);
```
## Generics
Son tipos que permiten escribir código _reutilizable y adaptable_ a diferentes tipos de datos sin perder la seguridad que ofrece el sistema de tipos de TypeScript. Un tipo genérico se define utilizando una variable de tipo entre ángulos (`< >`).
```js
// Usando la función con diferentes tipos:
const result1 = Array<number>(42); // T se infiere como número
const result2 = Array<string>("Hello"); // T se infiere como string
```
### Function
Con funciones genéricas podemos especificar y garantizar que dentro de una función typescript interprete la diferencia entre dos objetos, se garantiza que el objeto tipo _Y_ así como _U_ contengan sus propiedades y permitan el uso de estas luego de cualquier función o modificación.
```js
function mezclar<T, U>(objA:T, objB:U): T & U{
    return Object.assign(objA,objB);
}

const mergeObj = mezclar<{name: string}, {edad: number}>({name: 'Luis'}, {edad: 25});
console.log(mergeObj.name);
/////////////////////////////////////////////
interface Lengthy {
    length: number;
}

function contAndDescribe<T extends Lengthy>(element:T): [T , string]{
    let descriptionText = "No valor";
    if(element.length > 0){
        descriptionText = "tiene " + element.length + " elementos";
    }
    return [element, descriptionText];
}

console.log(contAndDescribe("Hola Amiga"));
```

### Key Function
Permite crear funciones genéricas para objetos la siguiente permite imprimir un valor _key_ del objeto y valida que exista este valor _key_ en el objeto
```js
function extractAndConvert<T extends object, U extends keyof T> (obj: T, key: U){
    return "Valor: " + obj[key];
}

extractAndConvert({name: "hola"}, "name");
```

### Class 
Permite crear clases genéricas que permitan funciones genéricas de objetos.
```js
class DataStorage<T> {
    private data: T[] = [];
    addItem(item: T){
        this.data.push(item);
    }
    removeItem(item: T){
        this.data.splice(this.data.indexOf(item),1);
    }
    getItems(){
        return [...this.data];
    }
}

const textStorage =  new DataStorage<string>();
textStorage.addItem("10");
const numberStorage =  new DataStorage<number>();
numberStorage.addItem(10);
```