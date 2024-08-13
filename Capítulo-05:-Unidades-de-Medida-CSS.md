## Unidades de Medida em CSS

CSS suporta diversas unidades de medida que ajudam a definir tamanhos e distâncias para elementos HTML.

### Unidades Absolutas

- **px (pixels):** Unidade fixa que não se altera com o tamanho da tela.
- **cm, mm, in:** Unidades de medida física (centímetros, milímetros, polegadas).

### Unidades Relativas

- **em:** Relativa ao tamanho da fonte do elemento pai.
- **rem:** Relativa ao tamanho da fonte do elemento raiz (`<html>`).
- **% (porcentagem):** Relativa ao valor do elemento pai.

## Exemplo de Unidades de Medida

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Unidades de Medida CSS</title>
    <style>
        .box-px {
            width: 100px;
            height: 100px;
            background-color: lightblue;
        }
        .box-em {
            width: 10em;
            height: 10em;
            background-color: lightgreen;
        }
        .box-rem {
            width: 10rem;
            height: 10rem;
            background-color: lightcoral;
        }
    </style>
</head>
<body>
    <div class="box-px">100px</div>
    <div class="box-em">10em</div>
    <div class="box-rem">10rem</div>
</body>
</html>
```

## Conclusão

Escolher a unidade de medida correta é crucial para um design responsivo e escalável. No próximo capítulo, exploraremos como as cores são aplicadas em CSS.
