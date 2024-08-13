## Manipulando Imagens com CSS

CSS permite controlar a aparência de imagens em suas páginas, desde seu tamanho até como elas se comportam no layout.

### Propriedades de Imagens

- **width e height:** Definem o tamanho da imagem.
- **border:** Adiciona bordas em torno de imagens.
- **border-radius:** Arredonda os cantos das imagens.
- **opacity:** Controla a transparência da imagem.

## Exemplo de Manipulação de Imagens

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Imagens em CSS</title>
    <style>
        .image {
            width: 150px;
            height: auto;
            border: 2px solid #ccc;
            border-radius: 10px;
            opacity: 0.9;
        }
    </style>
</head>
<body>
    <img class="image" src="https://via.placeholder.com/150" alt="Exemplo de Imagem">
</body>
</html>
```

## Conclusão

Manipular imagens com CSS é essencial para criar layouts visualmente equilibrados e responsivos. No próximo capítulo, veremos como estilizar links com CSS.
