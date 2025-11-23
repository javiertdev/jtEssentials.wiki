# jtEssentials.util

Aquí hay algunas funciones que pueden ser útiles en muchos aspectos.

> [!IMPORTANT]
> Importa jtEssentials directamente en tu proyecto.
>
> Para los ejemplos usaremos la importación directa `jtEssentials`
> ```typescript
> import jtEssentials from '@javiert.dev/essentials';
> ```

## Mask

Esta función permite aplicar una máscara a un texto, es decir, ordene el texto con una estructura específica. Por ejemplo, si deseas que un texto tenga un formato específico, como un número de teléfono o una fecha, un correo electrónico, etc.

> Máscaras:
>
> - `A` Letra
> - `0` Número
> - `X` Carácter secreto
> - `*` Cualquier caracter

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---:|:---:|:---:|:---:|:---|
| text | `String` | Obligatorio |  | Texto que deseas aplicar la máscara |
| mask | `String` | Obligatorio |  | Máscara que deseas aplicar al texto |
| invert | `Boolean` | Opcional | `false` | Si es `true`, invierte el orden de aplicación de la máscara |

### Estructura

```typescript
jtEssentials.util.mask(text: string, mask: string, invert: boolean = false): {public: string, private: string}
```

### Ejemplos de uso

```typescript
jtEssentials.util.mask('56912345678', '+00 0 0000 0000');
// {public: '+56 9 1234 5678', private: '+56 9 1234 5678'}

jtEssentials.util.mask('AFY12345678', 'AAA-0000XXXX');
// {public: 'AFY-1234****', private: 'AFY-12345678'}

jtEssentials.util.mask('123456789', '(000) 000-0000');
// {public: '(123) 456-7890', private: '(123) 456-7890'}

jtEssentials.util.mask('code:123', 'AAAA*000');
// {public: 'code:123', private: 'code:123'}

// Invertir la máscara es útil cuando se requiere el formateado de derecha a izquierda.
jtEssentials.util.mask('12345678', '0.000.000.000', true);
// {public: '12.345.678', private: '12.345.678'}
```

## Blob

Esta función permite convertir un texto a un blob, es decir, a un objeto binario que puede ser utilizado para almacenar datos en formato binario. Por ejemplo, si deseas almacenar una imagen o un archivo de audio, puedes utilizar esta función para convertir el texto a un blob.

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---:|:---:|:---:|:---:|:---|
| content | `String` | Obligatorio |  | Texto que deseas convertir a un blob |
| mime | `String` | Opcional | `text/plain` | Tipo de contenido que deseas aplicar al blob. Puedes usar los siguientes tipos: `text/plain`, `image/png`, `image/jpeg`, `application/pdf`, etc. |

### Estructura

```typescript
jtEssentials.util.blob(content: string, mime: string = 'text/plain'): string
```

### Ejemplos de uso

```typescript
let result = jtEssentials.util.blob('Hola mundo');
console.log(result);
//Resultado: "blob:https://localhost/708a5714-4c07-485b-8330-9dbfc661d6a8"
```

```typescript
let result = jtEssentials.util.blob(
    '...', // Contenido de la imagen
    'image/png',
);
console.log(result);
//Resultado: "blob:https://localhost/d89d5d7c-a3a6-4f0e-aaa9-d70af74d256c"
```

## Download

Esta función permite gatillar una descarga de una URL.

> [!TIP]
> Puedes combinar esta función con la función `blob` para descargar el blob generado.

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---:|:---:|:---:|:---:|:---|
| filename | `String` | Obligatorio |  | Nombre del archivo que deseas descargar |
| url | `String` | Obligatorio |  | URL que deseas descargar |

### Estructura

```typescript
jtEssentials.util.download(filename: string, url: string): void
```

### Ejemplos de uso

```typescript
jtEssentials.util.download('ejemplo.txt', 'https://example.com/ejemplo.txt');
jtEssentials.util.download('ejemplo.png', 'https://example.com/ejemplo.png');
jtEssentials.util.download('ejemplo.pdf', 'https://example.com/ejemplo.pdf');
jtEssentials.util.download('ejemplo.docx', 'https://example.com/ejemplo.docx');

jtEssentials.util.download('holaMundo.txt', jtEssentials.util.blob('Hola mundo'));
jtEssentials.util.download('ejemplo.png', jtEssentials.util.blob('...', 'image/png'));
```

## isMobile

Esta función permite detectar si el dispositivo es móvil o no.

### Parámetros

No requiere parámetros.

### Estructura

```typescript
jtEssentials.util.isMobile(): boolean
```

## Ejemplos de uso

```typescript
let result = jtEssentials.util.isMobile();
console.log(result);
//Resultado: true | false
```

## lang

### get

Esta función permite obtener el idioma configurado en el HTML `<html lang="{value}">`.

### Parámetros

No requiere parámetros.

### Estructura

```typescript
jtEssentials.util.lang.get(): string | null
```

### Ejemplos de uso

```typescript
let result = jtEssentials.util.lang.get();
console.log(result);
//Resultado: "es-ES" | "en-US" | null
```

### set

Esta función permite establecer el idioma en el HTML `<html lang="{value}">`.

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---:|:---:|:---:|:---:|:---|
| lang | `String` | Obligatorio |  | Idioma que deseas establecer |

### Estructura

```typescript
jtEssentials.util.lang.set(lang: string): void
```

### Ejemplos de uso

```typescript
jtEssentials.util.lang.set('es-ES');
```

### browser

Esta función permite obtener el idioma configurado en el navegador.

### Parámetros

No requiere parámetros.

### Estructura

```typescript
jtEssentials.util.lang.browser(): string
```

### Ejemplos de uso

```typescript
let result = jtEssentials.util.lang.browser();
console.log(result);
//Resultado: "es-ES" | "en-US" | etc.
```

## theme

### get

Esta función permite obtener el tema configurado en el HTML `<html theme="{value}">`.

### Parámetros

No requiere parámetros.

### Estructura

```typescript
jtEssentials.util.theme.get(): string | null
```

### Ejemplos de uso

```typescript
let result = jtEssentials.util.theme.get();
console.log(result);
//Resultado: "light" | "dark" | null
```

### set

Esta función permite establecer el tema en el HTML `<html theme="{value}">`.

### Parámetros

| Parámetro | Tipo | Requerido | Valor por defecto | Descripción |
|:---:|:---:|:---:|:---:|:---|
| theme | `String` | Obligatorio |  | Tema que deseas establecer |

### Estructura

```typescript
jtEssentials.util.theme.set(theme: string): void
```

### Ejemplos de uso

```typescript
jtEssentials.util.theme.set('dark');
```

### browser

Esta función permite obtener el tema configurado en el navegador.

### Parámetros

No requiere parámetros.

### Estructura

```typescript
jtEssentials.util.theme.browser(): 'dark' | 'light'
```

### Ejemplos de uso

```typescript
let result = jtEssentials.util.theme.browser();
console.log(result);
//Resultado: "dark" | "light"
```
