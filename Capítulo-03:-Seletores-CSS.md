## Tipos de Seletores

Seletores em CSS permitem que você escolha elementos HTML que deseja estilizar.

### Seletores Básicos

- **Seletor de Tipo:** Seleciona elementos pelo nome da tag.
  ```css
  p {
      color: blue;
  }
  ```
- **Seletor de Classe:** Seleciona elementos por nome de classe.
  ```css
  .classe {
      font-weight: bold;
  }
  ```
- **Seletor de ID:** Seleciona um único elemento por ID.
  ```css
  #id {
      border: 1px solid black;
  }
  ```

## Exemplo Prático

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Seletores CSS</title>
    <style>
        h1 {
            color: #333;
        }
        .destaque {
            background-color: yellow;
        }
        #titulo {
            text-transform: uppercase;
        }
    </style>
</head>
<body>
    <h1 id="titulo">CSS Seletores</h1>
    <p class="destaque">Este parágrafo está destacado.</p>
    <p>Outro parágrafo sem destaque.</p>
</body>
</html>
```

## Conclusão

Os seletores CSS são fundamentais para aplicar estilos a elementos específicos dentro de um documento HTML. No próximo capítulo, discutiremos como incluir CSS em suas páginas web.
