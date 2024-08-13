## Controlando o Redimensionamento com CSS

A propriedade `resize` em CSS permite que elementos sejam redimensionados pelo usuário, controlando a capacidade de ajuste de tamanho.

### Propriedades de Resize

- **resize:** Define se um elemento pode ser redimensionado (none, both, horizontal, vertical).

## Exemplo de Resize

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Resize em CSS</title>
    <style>
        .resize-both {
            width: 200px;
            height: 100px;
            overflow: auto;
            resize: both;
            border: 1px solid black;
            padding: 10px;
        }
        .resize-vertical {
            width: 200px;
            height: 100px;
            overflow: auto;
            resize: vertical;
            border: 1px solid black;
            padding: 10px;
        }
    </style>
</head>
<body>
    <div class="resize-both">Redimensionável em ambas as direções</div>
    <div class="resize-vertical">Redimensionável verticalmente</div>
</body>
</html>
```

## Conclusão

O redimensionamento de elementos pode ser útil para criar interfaces mais interativas e flexíveis. No próximo capítulo, veremos como citar textos com CSS.
