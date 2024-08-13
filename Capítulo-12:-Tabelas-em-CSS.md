## Estilizando Tabelas com CSS

CSS permite estilizar tabelas para melhorar sua aparência e tornar os dados mais legíveis.

### Propriedades de Tabelas

- **border-collapse:** Controla a aparência das bordas em tabelas.
- **border-spacing:** Define o espaçamento entre células de tabela.
- **text-align:** Alinha o texto dentro das células.
- **padding:** Adiciona espaçamento interno às células.

## Exemplo de Estilização de Tabelas

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Tabelas em CSS</title>
    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: left;
        }
        th {
            background-color: #f2f2f2;
        }
        tr:hover {
            background-color: #f5f5f5;
        }
    </style>
</head>
<body>
    <table>
        <tr>
            <th>Nome</th>
            <th>Idade</th>
            <th>Cidade</th>
        </tr>
        <tr>
            <td>Ana</td>
            <td>30</td>
            <td>São Paulo</td>
        </tr>
        <tr>
            <td>João</td>
            <td>25</td>
            <td>Rio de Janeiro</td>
        </tr>
    </table>
</body>
</html>
```

## Conclusão

A estilização de tabelas com CSS ajuda a apresentar dados de forma clara e organizada. No próximo capítulo, abordaremos as bordas em CSS.
