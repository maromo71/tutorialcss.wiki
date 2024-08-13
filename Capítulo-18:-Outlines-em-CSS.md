## Trabalhando com Contornos em CSS

Os contornos (ou outlines) são linhas desenhadas ao redor de elementos, fora de suas bordas, e são frequentemente usados para indicar foco.

### Propriedades de Contornos

- **outline-width:** Define a espessura do contorno.
- **outline-style:** Define o estilo do contorno (ex.: solid, dotted, dashed).
- **outline-color:** Define a cor do contorno.
- **outline-offset:** Define o espaçamento entre o contorno e a borda do elemento.

## Exemplo de Contornos

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Contornos em CSS</title>
    <style>
        .outline-example {
            border: 1px solid #ddd;
            outline: 2px dashed #f00;
            outline-offset: 5px;
            padding: 10px;
        }
    </style>
</head>
<body>
    <div class="outline-example">Exemplo de contorno</div>
</body>
</html>
```

## Conclusão

Contornos são úteis para acessibilidade e para realçar elementos quando focados. No próximo capítulo, vamos explorar as dimensões dos elementos em CSS.
