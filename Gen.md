# jtEssentials.gen

Aquí hay algunas funciones que pueden ser útiles para generar distintos datos muy útiles para pruebas.

> [!IMPORTANT]
> Importa jtEssentials directamente en tu proyecto.
>
> Para los ejemplos usaremos la importación directa `jtEssentials`
> ```typescript
> import jtEssentials from '@javiert.dev/essentials';
> ```

## Password

Esta función permite generar una contraseña aleatoria, con la longitud que le indiques y ajustes que le indiques.

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---:|:---:|:---:|:---:|:---|
| length | `Number` | Obligatorio | 8 | Longitud de la contraseña |
| config.vowels | `Boolean` | Opcional | true | Si deseas incluir vocales |
| config.consonants | `Boolean` | Opcional | true | Si deseas incluir consonantes |
| config.numbers | `Boolean` | Opcional | true | Si deseas incluir números |
| config.mayus | `Boolean` | Opcional | false | Si deseas incluir mayúsculas |
| config.special | `Boolean` | Opcional | false | Si deseas incluir caracteres especiales |
| config.hex | `Boolean` | Opcional | false | Si solo deseas incluir caracteres hexadecimales. Esto se sobrepone por encima de las demás configuraciones. |

### Estructura

```typescript
jtEssentials.gen.password(length: number, config: { vowels?: boolean, consonants?: boolean, numbers?: boolean, mayus?: boolean, special?: boolean, hex?: boolean }): string
```

### Ejemplos de uso

```typescript
let result = jtEssentials.gen.password(10, { vowels: true, consonants: true, numbers: true, mayus: true, special: true });
console.log(result);
//Resultado: "aB3!dEfG1h"
```

```typescript
let result = jtEssentials.gen.password(10, { vowels: false, consonants: false, numbers: false, special: true });
console.log(result);
//Resultado: "!@#$%^&*()"
```

```typescript
let result = jtEssentials.gen.password(10, { hex: true });
console.log(result);
//Resultado: "a1b2c3d4e5"
```

## Lorem Ipsum

Esta función permite generar un texto aleatorio, con la longitud que le indiques y ajustes que le indiques. Muy útil para rellenar textos en pruebas visuales o de carga de datos.

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---:|:---:|:---:|:---:|:---|
| quantity | `Number` | Opcional | 100 | Cantidad de palabras a generar |

### Estructura

```typescript
jtEssentials.gen.loremIpsum(quantity: number = 100): string
```

### Ejemplos de uso

```typescript
let result = jtEssentials.gen.loremIpsum(20);
console.log(result);
//Resultado: "Posuere faucibus ipsum volutpat odio urna odio placerat amet blandit, sem malesuada class platea inceptos fringilla varius class."
```

## IP

Esta función permite generar direcciones IP aleatorias en formato IPv4 o IPv6.

### Parámetros

No recibe parámetros.

### Estructura

```typescript
jtEssentials.gen.ip.v4(): string
jtEssentials.gen.ip.v6(): string
```

### Ejemplos de uso

```typescript
let result = jtEssentials.gen.ip.v4();
console.log(result);
//Resultado: "196.231.83.118"
```

```typescript
let result = jtEssentials.gen.ip.v6();
console.log(result);
//Resultado: "eb3d:9eb:1ed2:34d3:7860:f653:2ad4:8cb1"
```
