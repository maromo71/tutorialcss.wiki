## Trabalhando com Fontes em CSS

CSS oferece diversas propriedades para personalizar as fontes dos elementos HTML, permitindo uma grande variedade de estilos tipográficos.

### Propriedades de Fonte

- **font-family:** Define a família de fontes a ser usada.
- **font-size:** Define o tamanho da fonte.
- **font-weight:** Define a espessura da fonte (ex.: normal, bold).
- **font-style:** Define o estilo da fonte (ex.: normal, italic).
- **line-height:** Define o espaçamento entre linhas.

## Exemplo de Estilização de Fontes

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Fontes em CSS</title>
    <style>
        .default-font {
            font-family: Arial, sans-serif;
            font-size: 16px;
        }
        .custom-font {
            font-family: 'Courier New', Courier, monospace;
            font-size: 18px;
            font-weight: bold;
            font-style: italic;
        }
    </style>
</head>
<body>
    <p class="default-font">Esta é uma fonte padrão.</p>
    <p class="custom-font">Esta é uma fonte customizada.</p>
</body>
</html>
```

## Conclusão

O controle sobre as fontes é essencial para a apresentação textual em páginas web. No próximo capítulo, vamos abordar como estilizar o texto em CSS.
