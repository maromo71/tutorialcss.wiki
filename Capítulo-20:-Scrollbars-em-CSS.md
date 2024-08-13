## Estilizando Barras de Rolagem com CSS

CSS permite personalizar a aparência das barras de rolagem para melhorar a experiência do usuário.

### Propriedades de Barras de Rolagem

- **scrollbar-width:** Define a largura da barra de rolagem (auto, thin, none).
- **scrollbar-color:** Define a cor da barra de rolagem e do polegar.

## Exemplo de Estilização de Barras de Rolagem

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Barras de Rolagem em CSS</title>
    <style>
        .scrollbar-example {
            width: 200px;
            height: 100px;
            overflow-y: scroll;
            scrollbar-width: thin;
            scrollbar-color: rebeccapurple lightgrey;
        }
    </style>
</head>
<body>
    <div class="scrollbar-example">
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum et ligula in nunc bibendum fringilla a eu lectus.</p>
        <p>Phasellus venenatis nibh at quam laoreet, a hendrerit leo volutpat. Duis auctor, lorem vel consectetur gravida.</p>
    </div>
</body>
</html>
```

## Conclusão

Personalizar barras de rolagem pode proporcionar uma experiência de navegação mais fluida. No próximo capítulo, abordaremos o uso de blocos inline em CSS.
