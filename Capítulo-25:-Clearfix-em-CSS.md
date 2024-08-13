## Usando Clearfix para Solucionar Problemas de Flutuação

Clearfix é uma técnica em CSS para resolver problemas causados por elementos flutuantes que saem do fluxo normal do documento.

### Problema com Float

Quando elementos são flutuados, os contêineres que os envolvem podem colapsar, resultando em um layout quebrado.

### Solução Clearfix

O clearfix é uma maneira de limpar corretamente os elementos flutuantes, garantindo que o contêiner se expanda para conter esses elementos.

## Exemplo de Clearfix

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Clearfix em CSS</title>
    <style>
        .clearfix::after {
            content: "";
            display: table;
            clear: both;
        }
        .float-example {
            float: left;
            width: 100px;
            height: 100px;
            margin: 10px;
            background-color: lightblue;
        }
        .container {
            border: 2px solid red;
            padding: 10px;
        }
    </style>
</head>
<body>
    <div class="container clearfix">
        <div class="float-example">Caixa 1</div>
        <div class="float-example">Caixa 2</div>
    </div>
</body>
</html>
```

## Conclusão

A técnica clearfix é essencial para manter layouts consistentes ao usar elementos flutuantes. No próximo capítulo, exploraremos o uso de float em CSS.
