## Estilizando Listas com CSS

CSS permite personalizar a aparência de listas, alterando marcadores, espaçamentos e outras características.

### Propriedades de Listas

- **list-style-type:** Define o tipo de marcador (ex.: disc, circle, square, none).
- **list-style-position:** Define a posição dos marcadores (inside, outside).
- **list-style-image:** Usa uma imagem como marcador.

## Exemplo de Estilização de Listas

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Listas em CSS</title>
    <style>
        ul {
            list-style-type: square;
            padding: 0;
        }
        li {
            margin: 5px 0;
        }
    </style>
</head>
<body>
    <ul>
        <li>Item 1</li>
        <li>Item 2</li>
        <li>Item 3</li>
    </ul>
</body>
</html>
```

## Conclusão

A personalização de listas com CSS melhora a apresentação e a legibilidade das informações listadas. No próximo capítulo, exploraremos o uso de preenchimento (padding) em CSS.
