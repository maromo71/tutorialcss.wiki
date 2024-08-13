## Usando Inline Block com CSS

O CSS permite que elementos se comportem como blocos, mas dentro de uma linha, utilizando a propriedade `inline-block`.

### Propriedades de Inline Block

- **display: inline-block;** Combina características de elementos inline e block.
- **Permite definir dimensões (width, height) e margens/padding.**

## Exemplo de Inline Block

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Inline Block em CSS</title>
    <style>
        .inline-block-example {
            display: inline-block;
            width: 150px;
            height: 100px;
            margin: 10px;
            background-color: lightblue;
            vertical-align: top;
        }
    </style>
</head>
<body>
    <div class="inline-block-example">Caixa 1</div>
    <div class="inline-block-example">Caixa 2</div>
    <div class="inline-block-example">Caixa 3</div>
</body>
</html>
```

## Conclusão

O `inline-block` é útil para alinhar elementos horizontalmente enquanto mantém o controle sobre suas dimensões. No próximo capítulo, exploraremos dropdowns em CSS.
