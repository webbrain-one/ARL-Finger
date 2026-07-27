## Conversión de reglas de EHole(棱洞) a huellas de ARL


## Sintaxis de reglas de huellas de ARL

Versión compatible: ARL v2.6.1

Soporta cuatro campos: `body`, `title`, `header`, `icon_hash`. Se pueden utilizar `（）` para agrupar.

Los operadores soportados son: `=`, `==`, `&&`, `||`, `!`

Ejemplo: `body="Powered by WordPress" || body="<meta name=\"generator\" content=\"WordPress"`


| Operador       | Descripción                               | Ejemplo                       |
| ------------ | -------------------------------------------- | ---------------------------- |
| =       |     Si la cadena contiene         | body = "test"  |
| ==     | Si las cadenas son iguales             | title == "登录" |
| &&       | Determina si dos valores son verdaderos               | body = "test1" && body = "tes2" |
| ||  |  Determina si al menos uno de los dos valores es verdadero               | body = "test1" || body = "tes2" |
| !       | Operación lógica NOT sobre un valor               | !(body = "test")   |


## Conversión de reglas 

```shell
python3 main.py
```

## Uso directo

Iniciar sesión en ARL -> Gestión de huellas (Fingerprint Management) -> Subir huella -> Seleccionar finger.yml -> Subir

![导入指纹](./images/upload-finger.png)
