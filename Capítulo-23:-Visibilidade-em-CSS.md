## Controlando a Visibilidade com CSS

CSS oferece propriedades para controlar a visibilidade dos elementos, afetando como e se eles são exibidos.

### Propriedades de Visibilidade

- **visibility:** Controla a visibilidade sem remover o elemento do fluxo do documento (visible, hidden, collapse).
- **display:** Controla se o elemento é renderizado (block, none).

## Exemplo de Visibilidade

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Visibilidade em CSS</title>
    <style>
        .visible-example {
            visibility: visible;
        }
        .hidden-example {
            visibility: hidden;
        }
        .display-none-example {
            display: none;
        }
    </style>
</head>
<body>
    <p class="visible-example">Este texto é visível.</p>
    <p class="hidden-example">Este texto está oculto, mas ainda ocupa espaço.</p>
    <p class="display-none-example">Este texto não é exibido e não ocupa espaço.</p>
</body>
</html>
```

## Conclusão

Controlar a visibilidade dos elementos é vital para criar interfaces dinâmicas e responsivas. No próximo capítulo, veremos como lidar com overflow em CSS.
