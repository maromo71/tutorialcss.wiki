## Criando Dropdowns com CSS

Dropdowns são menus suspensos que aparecem ao interagir com um elemento, e podem ser criados facilmente com CSS.

### Estrutura de Dropdown

- Usa listas não ordenadas (`<ul>`) para definir itens do menu.
- Estiliza o menu e itens de lista para aparecer apenas quando ativados.

## Exemplo de Dropdown

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Dropdowns em CSS</title>
    <style>
        .dropdown {
            position: relative;
            display: inline-block;
        }
        .dropdown-content {
            display: none;
            position: absolute;
            background-color: #f9f9f9;
            min-width: 160px;
            box-shadow: 0px 8px 16px 0px rgba(0,0,0,0.2);
            z-index: 1;
        }
        .dropdown-content a {
            color: black;
            padding: 12px 16px;
            text-decoration: none;
            display: block;
        }
        .dropdown:hover .dropdown-content {
            display: block;
        }
    </style>
</head>
<body>
    <div class="dropdown">
        <button>Menu</button>
        <div class="dropdown-content">
            <a href="#">Link 1</a>
            <a href="#">Link 2</a>
            <a href="#">Link 3</a>
        </div>
    </div>
</body>
</html>
```

## Conclusão

Dropdowns são componentes de interface do usuário poderosos para economizar espaço e organizar conteúdo. No próximo capítulo, discutiremos a visibilidade dos elementos em CSS.
