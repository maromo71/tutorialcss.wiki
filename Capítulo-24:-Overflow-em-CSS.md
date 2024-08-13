## Lidando com Overflow em CSS

Overflow ocorre quando o conteúdo de um elemento é maior que o espaço disponível, e CSS oferece várias opções para lidar com isso.

### Propriedades de Overflow

- **overflow:** Define como lidar com o conteúdo que ultrapassa o elemento (visible, hidden, scroll, auto).
- **overflow-x e overflow-y:** Controla o overflow horizontal e vertical separadamente.

## Exemplo de Overflow

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Overflow em CSS</title>
    <style>
        .overflow-visible {
            width: 150px;
            height: 100px;
            border: 1px solid black;
            overflow: visible;
        }
        .overflow-hidden {
            width: 150px;
            height: 100px;
            border: 1px solid black;
            overflow: hidden;
        }
        .overflow-scroll {
            width: 150px;
            height: 100px;
            border: 1px solid black;
            overflow: scroll;
        }
    </style>
</head>
<body>
    <div class="overflow-visible">Conteúdo excessivo visível aqui...</div>
    <div class="overflow-hidden">Conteúdo excessivo oculto aqui...</div>
    <div class="overflow-scroll">Conteúdo com barra de rolagem aqui...</div>
</body>
</html>
```

## Conclusão

O controle de overflow é crucial para garantir que o conteúdo seja exibido de forma adequada em layouts responsivos. No próximo capítulo, exploraremos o conceito de clearfix em CSS.
