## Estilizando Links com CSS

CSS permite personalizar links em suas páginas, alterando sua aparência em diferentes estados.

### Estados de Links

- **:link:** Estilo para links não visitados.
- **:visited:** Estilo para links já visitados.
- **:hover:** Estilo quando o usuário passa o mouse sobre o link.
- **:active:** Estilo quando o link é clicado.

### Propriedades Comuns para Links

- **color:** Define a cor do link.
- **text-decoration:** Remove ou adiciona sublinhado ao link.
- **background-color:** Adiciona cor de fundo ao link.

## Exemplo de Estilização de Links

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Links em CSS</title>
    <style>
        a:link {
            color: blue;
            text-decoration: none;
        }
        a:visited {
            color: purple;
        }
        a:hover {
            color: red;
            background-color: yellow;
        }
        a:active {
            color: white;
            background-color: black;
        }
    </style>
</head>
<body>
    <a href="#">Exemplo de Link</a>
</body>
</html>
```

## Conclusão

Estilizar links melhora a experiência do usuário ao navegar em seu site. No próximo capítulo, exploraremos a estilização de tabelas com CSS.
