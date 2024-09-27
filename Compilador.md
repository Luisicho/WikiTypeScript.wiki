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
|`"sourceMap"` | Crea archivos `.js.map` que conectan el código de `.js` al código `.ts` para ver los archivos `.ts` en un buscador y poder hacer debug |
|`"outDir"`  | Especifica la ruta donde los archivos compilados se guardarán |
|`"rootDir"` | Especifica la ruta de los archivos que serán compilados |
|`"removeComments"` | Elimina todos los comentarios en el archivo `.js` compilado |
|`"noEmitOnError"` | Compila a pesar de detectar errores dentro del código de Typescript |
|`"strict"` | Activa todas las revisiones de strings las cuales son <ul><li>`"noImplicitAny"`</li><li>`"strictNullChecks"`</li><li>`"strictFunctionTypes"`</li><li>`"strictBindCallApply"`</li><li>`"strictPropertyInitialization"`</li><li>`"strictBuiltinIteratorReturn"`</li><li>`"noImplicitThis"`</li><li>`"useUnknownInCatchVariables"`</li><li>`"alwaysStrict"`</li><li>`"noUnusedLocals"`</li><li>`"noUnusedParameters"`</li><li>`"exactOptionalPropertyTypes"`</li><li>`"noImplicitReturns"`</li><li>`"noFallthroughCasesInSwitch"`</li><li>`"noUncheckedIndexedAccess"`</li><li>`"noImplicitOverride"`</li><li>`"noPropertyAccessFromIndexSignature"`</li><li>`"allowUnusedLabels"`</li><li>`"allowUnreachableCode"`</li></ul> |
