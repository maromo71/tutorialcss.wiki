## O que são Folhas de Estilos em Anexo?

Folhas de estilos em anexo, também conhecidas como folhas de estilos externas, são arquivos `.css` que contêm regras de estilo aplicáveis a um ou mais documentos HTML. Esse método é amplamente utilizado para manter a separação entre o conteúdo (HTML) e a apresentação (CSS), permitindo uma manutenção mais fácil e a reutilização dos estilos em várias páginas.

### Vantagens do Uso de Folhas de Estilos Externas

1. **Manutenção Simplificada:**
   - Alterações no design podem ser feitas em um único arquivo, afetando todas as páginas que utilizam essa folha de estilo.
   
2. **Reutilização:**
   - Estilos podem ser reutilizados em diferentes projetos, economizando tempo de desenvolvimento.
   
3. **Redução do Tamanho do HTML:**
   - O código CSS é mantido fora dos arquivos HTML, tornando o HTML mais limpo e focado apenas no conteúdo.

4. **Melhor Performance:**
   - Folhas de estilos em anexo podem ser armazenadas em cache pelos navegadores, resultando em um carregamento mais rápido das páginas em visitas subsequentes.

### Como Vincular uma Folha de Estilos Externa

Para anexar uma folha de estilos externa a um documento HTML, usa-se a tag `<link>` dentro do `<head>` do HTML. A sintaxe básica é:

```html
<link rel="stylesheet" href="estilos.css">
```

- **rel:** Especifica a relação entre o documento HTML e o arquivo vinculado (neste caso, é uma folha de estilo).
- **href:** Especifica o caminho para o arquivo `.css`.

### Exemplo de Vinculação de Folha de Estilos

Aqui está um exemplo prático de como usar uma folha de estilos em anexo:

#### Arquivo HTML (`index.html`):

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Folhas de Estilos em Anexo</title>
    <link rel="stylesheet" href="estilos.css">
</head>
<body>
    <h1>Bem-vindo ao Meu Site</h1>
    <p>Este é um exemplo de página usando uma folha de estilo externa.</p>
</body>
</html>
```

#### Arquivo CSS (`estilos.css`):

```css
/* Estilos para o título principal */
h1 {
    color: #2c3e50;
    font-family: Arial, sans-serif;
    text-align: center;
    margin-top: 50px;
}

/* Estilos para o parágrafo */
p {
    color: #34495e;
    font-family: 'Helvetica Neue', sans-serif;
    font-size: 18px;
    line-height: 1.6;
    text-align: justify;
    margin: 20px;
}
```

### Boas Práticas ao Usar Folhas de Estilos Externas

- **Organização dos Arquivos:** Mantenha os arquivos CSS em uma pasta específica, como `/css`, para uma estrutura de projeto organizada.
- **Nomenclatura Descritiva:** Nomeie os arquivos CSS de forma que reflitam seu propósito, como `estilos.css`, `layout.css`, etc.
- **Comentários:** Utilize comentários no CSS para descrever seções e facilitar a manutenção.

## Conclusão

As folhas de estilos em anexo são uma prática recomendada para qualquer projeto web, permitindo uma gestão eficiente dos estilos e uma experiência de desenvolvimento mais organizada. No próximo capítulo, vamos explorar o uso de unidades de medida em CSS.
