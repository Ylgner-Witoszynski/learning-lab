# 📘 Dia 06 — Encerramento do HTML5 e introdução ao CSS3

> Revisão do exercício final de HTML5, fechamento do módulo e primeiros conceitos de CSS3.

---

## 🗺️ Conteúdo da aula

| Aula | Tema |
| --- | --- |
| HTML5 — Aula 38 | Resolução do projeto final com quatro páginas |
| HTML5 — Aula 39 | Revisão e encerramento do módulo |
| HTML5 — Aula 40 | Prova final e certificado |
| CSS3 — Aulas 01 e 02 | Introdução: o que é CSS e como usá-lo |
| CSS3 — Aula 03 | Primeiro código CSS e formas de aplicar estilos |
| CSS3 — Aula 04 | Inspeção e edição de estilos com DevTools |

## 🧱 Projeto final de HTML5

O exercício reúne os conceitos do módulo em um site de quatro páginas para um escritório de contabilidade fictício:

| Arquivo | Conteúdo |
| --- | --- |
| `index.html` | Apresentação e navegação do site |
| `sobre.html` | Informações sobre o escritório |
| `servicos.html` | Serviços de contabilidade e consultoria |
| `contato.html` | Dados de contato e formulário |

### Estrutura do documento

Uma página começa com a declaração do tipo de documento. O atributo `lang` informa o idioma; `charset` define a codificação; `viewport` ajuda a página a se adaptar a telas menores.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Escritório ABC</title>
</head>
<body>
    <!-- Conteúdo da página -->
</body>
</html>
```

### Semântica e navegação

- Use `<nav>` para agrupar os links principais do site.
- Use `<main>` para o conteúdo principal daquela página.
- Use `<section>` para agrupar conteúdo relacionado, com um título apropriado.
- Mantenha os títulos em ordem lógica: um `<h1>` para o assunto principal e subtítulos conforme a hierarquia.
- Use links relativos, como `href="servicos.html"`, para navegar entre páginas do mesmo projeto.

### Imagens e acessibilidade

O `alt` descreve a informação transmitida pela imagem. Se a imagem for decorativa, use um texto alternativo vazio (`alt=""`). O `lang`, a hierarquia de títulos e os elementos semânticos também ajudam tecnologias assistivas a interpretar a página.

### Formulário e contato

Associe cada `<label>` ao campo correspondente usando `for` e `id`. Atributos como `required` pedem que o navegador valide o preenchimento antes do envio. Use `<textarea>` para mensagens longas e um `<button type="submit">` para enviar.

O formulário do exercício estrutura a interface e pode aplicar validações do navegador; para receber e processar mensagens, o projeto precisaria de um serviço de back-end ou integração equivalente.

Use `<address>` quando apresentar informações de contato do autor ou da organização, como e-mail e endereço.

## 🏁 Encerramento do módulo HTML5

O módulo percorre estrutura de documentos, textos, imagens, links, listas, tabelas, formulários, mídia, HTML semântico e acessibilidade. A prova final e a emissão do certificado fazem parte do encerramento do curso.

## 🎨 Primeiros passos com CSS3

HTML organiza o conteúdo; CSS controla sua apresentação visual, como cores, fontes, espaçamentos e layout.

### Três formas de aplicar CSS

**Inline:** fica no atributo `style` do próprio elemento. É útil para demonstrações curtas, mas difícil de manter em páginas maiores.

```html
<p style="color: white;">Texto de exemplo</p>
```

**Interno:** fica em um bloco `<style>` dentro do `<head>`.

```html
<style>
    h1 {
        color: white;
    }
</style>
```

**Externo:** fica em um arquivo `.css` separado e é conectado pelo `<link>`. Essa forma facilita reutilizar e manter os estilos.

```html
<link rel="stylesheet" href="style.css">
```

```css
p {
    color: white;
    font-size: 1.25rem;
}
```

### Anatomia de uma regra CSS

```css
seletor {
    propriedade: valor;
}
```

O seletor escolhe os elementos; a propriedade indica o que será alterado; o valor define o estilo. Por exemplo, `p` seleciona parágrafos, `color` é a propriedade e `white` é o valor.

### DevTools

As ferramentas do desenvolvedor do navegador permitem inspecionar elementos e experimentar alterações de CSS. Abra-as com `F12` ou `Ctrl+Shift+I`, selecione um elemento e observe suas regras e estilos calculados. As mudanças feitas ali são temporárias; para mantê-las, atualize o arquivo CSS do projeto.

## ✅ Checklist de revisão

- [ ] Consigo explicar o papel de `lang`, `charset` e `viewport`.
- [ ] Sei quando usar `<nav>`, `<main>`, `<section>` e `<address>`.
- [ ] Associo rótulos aos campos do formulário e descrevo imagens com `alt`.
- [ ] Entendo a diferença entre HTML e CSS.
- [ ] Reconheço CSS inline, interno e externo.
- [ ] Sei identificar seletor, propriedade e valor em uma regra CSS.
- [ ] Consigo inspecionar estilos com DevTools e salvar alterações no arquivo correto.

---

📚 **Próximo passo:** continuar praticando CSS com cores, backgrounds, bordas e as demais propriedades do módulo.
