## Fundos em CSS

CSS permite personalizar o fundo de elementos HTML de diversas maneiras, desde cores sólidas até imagens de fundo e gradientes.

### Propriedades de Fundo

- **background-color:** Define a cor de fundo de um elemento.
- **background-image:** Aplica uma imagem de fundo.
- **background-repeat:** Define se a imagem de fundo se repete (e como).
- **background-size:** Define o tamanho da imagem de fundo.
- **background-position:** Posiciona a imagem de fundo.

## Exemplo de Aplicação de Fundos

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Fundos em CSS</title>
    <style>
        .solid-background {
            background-color: #ffdead;
            padding: 20px;
        }
        .image-background {
            background-image: url('https://via.placeholder.com/150');
            background-repeat: no-repeat;
            background-size: cover;
            height: 150px;
            width: 150px;
        }
        .gradient-background {
            background: linear-gradient(to right, #ff7e5f, #feb47b);
            height: 150px;
            width: 100%;
        }
    </style>
</head>
<body>
    <div class="solid-background">Fundo sólido</div>
    <div class="image-background">Imagem de fundo</div>
    <div class="gradient-background">Gradiente de fundo</div>
</body>
</html>
```

## Conclusão

Os fundos são uma parte essencial do design visual, permitindo criar efeitos visuais impactantes. No próximo capítulo, exploraremos as fontes em CSS.
