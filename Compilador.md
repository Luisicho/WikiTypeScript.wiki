# Configuración de compilador
El archivo de configuración del compilador es iniciado con la bandera `--init` dentro del comando `tsc` este archivo lleva por nombre `tsconfig.json` y contiene muchas configuraciones para que el compilador, estas configuraciones son las siguientes.

| Configuración | Descripción |
| :---          |    :----    |
|`"exclude"` | Sirve para excluir todos los archivos o carpetas que no se desean ser compilador por typescript |
|`"include"` | Es utilizado para especificar que será compilado por typescript (carpetas o archivos)|
|`"files"`   | Es utilizado para especificar solo los archivos que serán compilados por typescript  |

## CompilerOption
Esta es una configuración del compilador typescript la cual cuenta con muchas propiedades, estas serán mencionadas a continuacion.

| Configuración | Descripción |
| :---          |    :----    |
|`"target"` | Selecciona que versión de Javascript va a compilar |
|`"lib"` | Especifica cuales librerías o archivos serán incluidos que se utilizarán en el runtime environment|
|`"allowJs"` | Los archivos `.js` serán también compilados por typescript |
|`"checkJs"` | Los archivos `.js` serán revisados por posibles errores mas no compilados |