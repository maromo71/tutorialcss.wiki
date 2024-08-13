## O que é CSS?

CSS (Cascading Style Sheets) é uma linguagem de design usada para descrever a apresentação de documentos escritos em HTML ou XML. Com CSS, podemos controlar o layout, as cores, as fontes e outros aspectos visuais das páginas web.

## Por que usar CSS?

- **Separação de Conteúdo e Estilo:** Facilita a manutenção e atualização do design.
- **Reutilização de Estilos:** Aplicação de estilos consistentes em várias páginas.
- **Melhorar a Experiência do Usuário:** Tornar os sites mais atraentes e interativos.

## Exemplos Básicos de CSS

### Exemplo 1: Aplicação de Estilo a um Parágrafo

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Exemplo de CSS</title>
    <style>
        p {
            color: blue;
            font-size: 18px;
            font-family: Arial, sans-serif;
        }
    </style>
</head>
<body>
    <p>Este é um exemplo de parágrafo estilizado com CSS.</p>
</body>
</html>
```

### Exemplo 2: Estilo Externo

Crie um arquivo `styles.css`:

```css
body {
    background-color: #f0f0f0;
}

h1 {
    color: #333;
    text-align: center;
}
```

E o referencie no seu documento HTML:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Exemplo de CSS Externo</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Bem-vindo ao Tutorial CSS</h1>
</body>
</html>
```

## Conclusão

CSS é essencial para o design moderno de websites, permitindo criar páginas visualmente atraentes e funcionais. Nos próximos capítulos, exploraremos mais profundamente suas capacidades e aplicações.
