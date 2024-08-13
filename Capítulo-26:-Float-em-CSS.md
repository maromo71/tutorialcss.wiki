## Trabalhando com Float em CSS

A propriedade `float` permite que elementos sejam empurrados para a esquerda ou direita, permitindo que outros elementos flutuem ao seu redor.

### Usos Comuns de Float

- Criar layouts de colunas.
- Envolver texto ao redor de imagens.
- Estruturar elementos para layout específico.

## Exemplo de Float

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Float em CSS</title>
    <style>
        .float-left {
            float: left;
            width: 150px;
            margin: 10px;
            background-color: lightcoral;
            padding: 10px;
        }
        .float-right {
            float: right;
            width: 150px;
            margin: 10px;
            background-color: lightgreen;
            padding: 10px;
        }
    </style>
</head>
<body>
    <div class="float-left">Flutuando à esquerda</div>
    <div class="float-right">Flutuando à direita</div>
    <p>Este texto é envolvido pelos elementos flutuantes. A propriedade float permite criar layouts dinâmicos.</p>
</body>
</html>
```

## Conclusão

O float é uma ferramenta poderosa para layout, mas pode causar problemas se não for usado com cuidado. No próximo capítulo, vamos explorar o uso de setas em CSS.
