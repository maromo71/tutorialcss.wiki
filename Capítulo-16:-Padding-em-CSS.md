## Controlando o Preenchimento com CSS

O padding, ou preenchimento, controla o espaço interno de um elemento, entre seu conteúdo e suas bordas.

### Propriedades de Padding

- **padding-top, padding-right, padding-bottom, padding-left:** Define o preenchimento específico para cada lado do elemento.
- **padding:** Define o preenchimento de todos os lados de uma vez (ordem: topo, direita, baixo, esquerda).

### Valores de Padding

- **Valores Absolutos:** Como `px`, `cm`.
- **Valores Relativos:** Como `%`.

## Exemplo de Padding

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Padding em CSS</title>
    <style>
        .padding-example {
            background-color: lightblue;
            padding: 20px;
            border: 1px solid #000;
        }
    </style>
</head>
<body>
    <div class="padding-example">Exemplo de padding</div>
</body>
</html>
```

## Conclusão

O controle do padding permite ajustar o espaçamento interno dos elementos para um layout mais harmônico. No próximo capítulo, veremos como trabalhar com o cursor em CSS.
