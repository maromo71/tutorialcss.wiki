## Criando Setas com CSS

CSS permite a criação de setas visuais usando apenas propriedades de estilo, sem a necessidade de imagens.

### Estrutura de Setas

As setas são tipicamente criadas usando bordas de elementos, com uma combinação de valores transparentes e coloridos.

## Exemplo de Setas

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Setas em CSS</title>
    <style>
        .arrow-up {
            width: 0; 
            height: 0; 
            border-left: 20px solid transparent;
            border-right: 20px solid transparent;
            border-bottom: 20px solid black;
        }
        .arrow-down {
            width: 0; 
            height: 0; 
            border-left: 20px solid transparent;
            border-right: 20px solid transparent;
            border-top: 20px solid black;
        }
        .arrow-right {
            width: 0; 
            height: 0; 
            border-top: 20px solid transparent;
            border-bottom: 20px solid transparent;
            border-left: 20px solid black;
        }
        .arrow-left {
            width: 0; 
            height: 0; 
            border-top: 20px solid transparent;
            border-bottom: 20px solid transparent;
            border-right: 20px solid black;
        }
    </style>
</head>
<body>
    <div class="arrow-up"></div>
    <div class="arrow-down"></div>
    <div class="arrow-right"></div>
    <div class="arrow-left"></div>
</body>
</html>
```

## Conclusão

Criar setas com CSS é uma técnica útil para designs de interface sem a necessidade de imagens. No próximo capítulo, discutiremos como trabalhar com redimensionamento em CSS.
