## Introdução ao CSS Grid Layout

CSS Grid Layout é um poderoso sistema de layout bidimensional que permite criar layouts complexos e responsivos com facilidade.

### Conceitos Básicos do Grid

- **Grid Container:** Um elemento com a propriedade `display: grid;`.
- **Grid Items:** Elementos filhos diretos do grid container.
- **Grid Lines:** Linhas horizontais e verticais que dividem o grid.
- **Grid Tracks:** Espaços entre as linhas, formam as colunas e linhas do grid.
- **Grid Cells:** Espaço entre duas linhas verticais e duas linhas horizontais.

### Propriedades Principais do Grid

- **grid-template-columns:** Define o número e tamanho das colunas.
- **grid-template-rows:** Define o número e tamanho das linhas.
- **grid-gap:** Define o espaçamento entre as células do grid.
- **grid-area:** Define uma área específica do grid.

## Exemplo de CSS Grid Layout

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>CSS Grid Layout</title>
    <style>
        .grid-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-template-rows: auto;
            grid-gap: 10px;
            padding: 10px;
            background-color: #f1f1f1;
        }
        .grid-item {
            background-color: #2196F3;
            color: white;
            border-radius: 4px;
            padding: 20px;
            font-size: 20px;
            text-align: center;
        }
    </style>
</head>
<body>
    <div class="grid-container">
        <div class="grid-item">1</div>
        <div class="grid-item">2</div>
        <div class="grid-item">3</div>
        <div class="grid-item">4</div>
        <div class="grid-item">5</div>
        <div class="grid-item">6</div>
    </div>
</body>
</html>
```

## Conclusão

O CSS Grid Layout é uma ferramenta essencial para criar layouts modernos e responsivos. Sua flexibilidade e poder tornam-no uma escolha ideal para desenvolver designs complexos. Explore suas possibilidades para construir layouts incríveis.
