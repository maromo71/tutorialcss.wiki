## Controlando o Cursor com CSS

CSS permite alterar o estilo do cursor do mouse quando ele passa sobre elementos, proporcionando feedback visual para o usuário.

### Propriedades do Cursor

- **cursor:** Define a aparência do cursor (ex.: default, pointer, text, wait, help, etc.).

## Exemplo de Estilização do Cursor

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Cursor em CSS</title>
    <style>
        .pointer-cursor {
            cursor: pointer;
        }
        .wait-cursor {
            cursor: wait;
        }
        .text-cursor {
            cursor: text;
        }
    </style>
</head>
<body>
    <div class="pointer-cursor">Passe o mouse aqui para o cursor de ponteiro</div>
    <div class="wait-cursor">Passe o mouse aqui para o cursor de espera</div>
    <div class="text-cursor">Passe o mouse aqui para o cursor de texto</div>
</body>
</html>
```

## Conclusão

A personalização do cursor pode melhorar a usabilidade do site, fornecendo dicas visuais sobre o comportamento esperado. No próximo capítulo, discutiremos como trabalhar com contornos (outlines) em CSS.
