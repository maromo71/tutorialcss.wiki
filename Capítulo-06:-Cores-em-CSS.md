## Trabalhando com Cores em CSS

CSS oferece diversas maneiras de definir cores para elementos HTML, permitindo personalizar completamente o visual de suas páginas.

### Formas de Definir Cores

- **Nomes de Cores:** `red`, `blue`, `green`, etc.
- **Valores Hexadecimais:** `#ff0000`, `#00ff00`, `#0000ff`.
- **Valores RGB:** `rgb(255, 0, 0)`, `rgb(0, 255, 0)`, `rgb(0, 0, 255)`.
- **Valores RGBA:** `rgba(255, 0, 0, 0.5)` para incluir opacidade.

## Exemplo de Aplicação de Cores

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Cores em CSS</title>
    <style>
        .hex-color {
            color: #ff6347;
        }
        .rgb-color {
            color: rgb(60, 179, 113);
        }
        .rgba-color {
            color: rgba(255, 99, 71, 0.5);
        }
    </style>
</head>
<body>
    <p class="hex-color">Esta é uma cor hexadecimal.</p>
    <p class="rgb-color">Esta é uma cor RGB.</p>
    <p class="rgba-color">Esta é uma cor RGBA com opacidade.</p>
</body>
</html>
```

## Conclusão

A utilização de cores em CSS é fundamental para o design visual. No próximo capítulo, exploraremos o uso de fundos em CSS.
