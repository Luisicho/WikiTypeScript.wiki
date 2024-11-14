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

### Variables
Existen diferencias entre las formas de etiquetar una variable las formas comunes para etiquetar son

#### let
Esta declaración permite crear una variable dentro del bloque de código a utilizar, en este caso `variable` solamente puede ser utilizada dentro del if, ya que la declaración let maneja su funcionalidad dentro de bloques de código.
```js
if (true) {
  let variable = true;
}
console.log(variable) // Error porque no existe variable
```
#### var
Esta declaración permite crear una variable que es varias ocasiones se vuelve global para acceso dentro de otros métodos, `var` crea variables mas globales accesibles en otros documentos JavaScript.
```js
if (true) {
  var variable = true;
}
console.log(variable) // Imprime el valor de variable
```
#### const
Esta declaración permite que la variable sea única y no pueda ser remplazada, se convierte en una constante dentro del codigo.
```js
const variable = 2;
variable = "Hola" // Error por constante
```
### Operadores
Existen operadores para el uso de objetos y variables que facilitan su manejo e interacción.

#### Spread
Existe un operado llamado _Spread_ el cual ayuda a separar un array o un objeto en partes para su uso, este operador se puede utilizar colocando `...` antes del objeto o el array, este operador crea un arreglo separado por comas.
```js
const hob = ["Futbol", "Video Juegos"];
const extraHob = ["Brincar"];
extraHob.push(...hob); //Agrego hob a extraHob
const num = {
    valor: 2,
    signo: "+"
}
const copiNum = {...num} //Copia de el objeto
```
##### Rest Parameters
Estos son un tipo de parámetros que van en concordancia con el operador Spread, permite especificar un numero infinito de variables de función, creando un arreglo separado por comas.
```js
const sumatoria = (...numbers: number[]) => {
  //Metodo para sumar todas las variables
  numbers.reduce((curResult, curValue) => {
    return curResult + curValue;
  }, 0);
};
const addNumeros = sumatoria(1,2,3,4,5,6);
console.log(addNumeros);
```
#### Destructuring
Se utiliza para desfragmentar un array a variables u objetos, puede desfragmentar objetos o arrays.
```js
const hobies = ["Hobby1", "Hobby2", "Hobby3"];
const [hobby1, hobby2, ...demasHobbyes] = hobies; //Desfragmentando array en variables
console.log(hobies, hobby1, hobby2);

const personita = {
  nombre: "Luis",
  edad: 3,
};
const { edad, nombre } = personita; //Desfragmentando objeto en variables
console.log(personita, edad, nombre);
```
#### Nullish
Valida si solo si la variable es _null_ o _undefined_
```js
const input = undefined;
const data = input ?? "DEFAULT"
//Imprime default
console.log(data);
```
##Clases
Una clase es una forma de representar un objeto o un concepto de la vida real a código, las clases tienen entonces características, métodos y constructores.
```js
class Manzana{
   // Caracteristicas
   color:string;
   sabor:string;
   // Constructor
   constructor(c:string,s:string){
      this.color = c;
      this.sabor = s;
   }
   // Metodos
   descripcion(){
      console.log("Color: " + this.color + " Sabor: " + this.sabor);
   }
}
```
### Público y Privado
Al declarar las características de un objeto es posible etiquetar las mismas para limitar su uso y generar extra-seguridad dentro del objeto. El etiquetado `publico` esta asignado por defecto, todas las características publicas pueden ser modificadas y leídas por cualquier situación donde este objeto se declare. El etiquetado `privado` permite privatizar las características de la clase y permite que solamente pueda ser accesible y leída dentro de los métodos o funciones dentro de la clase.
```js
class Manzana{
   // Caracteristicas
   public color:string;
   private sabor:string;
}
```
#### Shorting
El etiquetado y declaración de características del objeto puede simplificarse dentro del constructor de la siguiente manera.
```js
class Manzana{
   // Caracteristicas
   //public color:string;
   //private sabor:string;
   constructor(public color:string, private sabor:string){
   }
}
```
#### Propiedades
Dentro de un etiquetado de características del objeto es posible colocar propiedades extras para el uso de esta característica, una de ellas es el readonly que permite tener estática una característica sin poder modificar y solamente leer.
```js
class Manzana{
   // Caracteristicas
   //public color:string;
   //private sabor:string;
   constructor(private readonly id:string, public color:string, private sabor:string){}
}
```
### Inherencia
La Inherencia es la forma en cómo se heredan de un objeto a otro las propiedades, similar a como pasa en la vida real donde los padres heredan características a sus hijos, aquí sucede lo mismo y se propicia agregando la palabra extends al nombre de la clase.
```js
class Department {
  private employees: string [] = [];
  constructor(private readonly id: string,public name: string){}
}
class ITDepartment extends Department{
  constructor(id: string, private admins: string[]){
    super(id,"IT") //Constructor de Padre
  }
}
```
#### Protected
Este es un etiquetado especial utilizado para clases con `inherencia`, es similar al etiquetado `private` con la condición que puede ser utilizado con clases que se unan a ella.
```js
class Department {
  protected employees: string [] = [];
  constructor(private readonly id: string,public name: string){}
}
class ITDepartment extends Department{
  constructor(id: string, private admins: string[]){
    super(id,"IT") //Constructor de Padre
    console.log(this.employees)
  }
}
```
### Get-Set
Estas son métodos utilizadas para el manejo de características de un objeto, dichos métodos son comunes entre objetos y traen o modifican una característica, esto es una capa más de seguridad.
```js
class Department {
  // name: string;
  protected employees: string [] = [];
  get Employees(){
    return this.employees;
  }
  set Employees(E:string[]){
    this.Employees = E;
  }
}
```
### Static
Son etiquetados que permiten utilizar funciones o variables sin necesidad de iniciar un objeto, son funciones públicas que sirven de utilidad.
```js
class Department {
  static añoActual = 2024;
  static createEmployee(name: string) {
    return { name: name };
  }
}
const empleado = Department.createEmployee("luis");
const año = Department.añoActual;
```
### Abstract
Este etiquetado funciona como un blueprint, el cual permite crear una clase y métodos abstractos, todos los métodos abstractos deben de pertenecer a las clases que lo heredan (`extends`) y no pueden ser inicializadas como un objeto (`new`)
```js
abstract class Department {
   abstract describe(this: Department): void; 
}
class ITDepartment extends Department {
   constructor(id: string, private admins: string[]){
    super(); //Constructor de Padre
  }
  describe(this: Department){
    console.log("It Departamento");
  };
}
```
### Interface
Funciona como un plano de un objeto, donde se colocan sus características y funciones.
```js
interface Person {
    name: string;
    age: number;
    agree(frase: string): void;
}
let user1: Person;
user1 = {
    name: "Luis",
    age: 30,
    agree(frase:string){
        console.log(frase);
    }
}
```
#### Implements
Es la forma de etiquetar una clase la cual utilizaría la `Interface` antes configurada la clase con esta etiqueta está obligada a utilizar las características como los métodos de la `Interface`
```js
interface Saludo {
  name: string;
  agree(frase: string): void;
}
class Persona implements Saludo {
  name: string;
  age = 30;
  constructor(n: string) {
    this.name = n;
  }
  agree(frase: string): void {
    console.log(frase);
  }
}
```
### Optional Properties
Son propiedades opcionales que ayudan a asignar o permitir una variable opcional. la variable opcional se representa con un `?` luego de el nombre de la variable y la variable por defecto se representa con un `=` para después agregar el valor por defecto.
```js
class Persona {
  name?: string;
  age = 30;
  constructor(n?: string = "Hola") {
    this.name = n;
  }
  agree(frase: string): void {
    console.log(frase);
  }
}
```
#### Intersección
Esta es un operador encargado de unir las intersecciones de tipos o incluso interfaces. Es utilizado con el signo `&` y se coloca entre los tipos o interfaces.
```js
type Admin = {
    name: string;
    activo: boolean;
}
type Employee = {
    name: string;
    startDate: Date;
}
type ElevatedEmployee = Admin & Employee;
const e1: ElevatedEmployee = {
    name:"Luis",
    activo: true,
    startDate: new Date()
}
// --------------------------------
type Combinable = string | number;
type Numeric = number | boolean;
type Universal = Combinable & Numeric;
```