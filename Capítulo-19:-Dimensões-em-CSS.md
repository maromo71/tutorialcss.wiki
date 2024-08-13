## Controlando Dimensões com CSS

CSS permite controlar a largura e altura dos elementos para criar layouts responsivos e bem organizados.

### Propriedades de Dimensão

- **width:** Define a largura de um elemento.
- **height:** Define a altura de um elemento.
- **max-width e max-height:** Define as dimensões máximas.
- **min-width e min-height:** Define as dimensões mínimas.

## Exemplo de Dimensões

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Dimensões em CSS</title>
    <style>
        .dimension-example {
            width: 200px;
            height: 100px;
            background-color: lightcoral;
        }
        .responsive-example {
            max-width: 100%;
            height: auto;
            background-color: lightgreen;
        }
    </style>
</head>
<body>
    <div class="dimension-example">Dimensões fixas</div>
    <div class="responsive-example">Dimensões responsivas</div>
</body>
</html>
```

## Conclusão

O controle preciso das dimensões é fundamental para criar layouts eficientes e responsivos. No próximo capítulo, discutiremos como trabalhar com barras de rolagem em CSS.
