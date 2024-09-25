# Scripting
En este apartado se colocarán algunos comandos y su función para compilar dentro de typescript.
## tsc
Typescript tiene como función principal la compilación de un archivo `.ts` se utiliza en una consola o terminal, además es importante especificar la variable global para poder ejecutar este comando (en Windows). Esta variable se encuentra en la ruta `C:\Users\{USER}\AppData\Roaming\npm`
```bash
tsc app.ts
```
## Banderas
Dentro de cada comando existen banderas las cuales ayudan a ejecutar el comando con diversas funcionalidades estas son las siguientes

| Bandera     | Descripción | Ejemplo |
| :---        |    :----:   | :---    |
| `--watch`   | Esta bandera ayuda a ejecutar el comando `tsc` todo el tiempo cada vez que se guarda el documento compilado | `tsc app.js --watch`|
| `--watch`   | Esta bandera ayuda a ejecutar el comando `tsc` todo el tiempo cada vez que se guarda el documento compilado | `tsc app.js --watch`|