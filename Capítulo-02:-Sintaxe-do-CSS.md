## Estrutura Básica

A sintaxe do CSS é composta por seletores e regras. Cada regra é composta por um seletor e um bloco de declaração. O seletor especifica o elemento HTML ao qual a regra se aplica, enquanto o bloco de declaração contém propriedades e valores.

### Exemplo de Sintaxe

```css
/* Comentário em CSS */
seletor {
    propriedade: valor;
}
```

### Exemplo Prático

```css
h1 {
    color: #4CAF50;
    font-size: 24px;
    text-align: center;
}
```

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Sintaxe do CSS</title>
    <style>
        h1 {
            color: #4CAF50;
            font-size: 24px;
            text-align: center;
        }
    </style>
</head>
<body>
    <h1>Exemplo de Sintaxe do CSS</h1>
</body>
</html>
```

## Comentários no CSS

Os comentários são usados para explicar o código ou para deixar notas. Eles são ignorados pelos navegadores.

```css
/* Este é um comentário */
p {
    color: red;
}
```

## Conclusão

Compreender a sintaxe do CSS é fundamental para aplicar estilos eficazes e criar layouts impressionantes. O próximo capítulo abordará seletores em maior detalhe.
