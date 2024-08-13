## Métodos de Inclusão

Existem três maneiras principais de incluir CSS em um documento HTML:

### CSS Inline

Adiciona estilos diretamente aos elementos HTML usando o atributo `style`.

```html
<p style="color: red; font-size: 20px;">Texto em vermelho.</p>
```

### CSS Interno

Define estilos dentro do elemento `<style>` no cabeçalho de um documento HTML.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>CSS Interno</title>
    <style>
        p {
            color: green;
        }
    </style>
</head>
<body>
    <p>Texto em verde.</p>
</body>
</html>
```

### CSS Externo

Usa um arquivo separado com a extensão `.css`, referenciado no documento HTML com a tag `<link>`.

**Arquivo `styles.css`:**

```css
p {
    color: blue;
}
```

**Documento HTML:**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>CSS Externo</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <p>Texto em azul.</p>
</body>
</html>
```

## Conclusão

Escolher o método certo para incluir CSS depende do contexto e da escala do seu projeto. Nos próximos capítulos, exploraremos propriedades específicas e como elas podem ser usadas para criar designs atraentes.
