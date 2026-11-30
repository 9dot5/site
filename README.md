# Sweats Electro 2017 (`9dot5/site`)

Protótipo estático de fevereiro de 2017 para um formulário de encomenda de camisolas (*Sweats Electro 2017*), composto por HTML, CSS e uma imagem de exemplo.

## Estado e relação com `9dot5/9dot5.github.io`

- **Estado:** experiência/protótipo histórico estático, sem backend nem submissão funcional de encomendas.
- **Relação com `9dot5/9dot5.github.io`:** repositório independente; não faz parte nem é publicado pelo portfólio pessoal em `9dot5/9dot5.github.io`.

## Ficheiros

- `index.html` — página estática com imagem de demonstração e formulário base em Bootstrap 3.3.7.
- `style.css` — folha de estilos rascunho (não ligada em `index.html`).
- `pic_mountain.jpg` — imagem placeholder usada na demonstração.
- `LICENSE` — licença Mozilla Public License 2.0 (MPL-2.0).

## Pré-visualização local

Abrir `index.html` diretamente no navegador ou servir a pasta localmente:

```bash
python3 -m http.server 8000
```

## Limitações conhecidas

- O formulário não tem `action` nem backend configurado para registar encomendas; o campo de seleção de ficheiro (`#input-20`) encontra-se fora do `<form>`.
- `style.css` não está incluído em `index.html` (define fundo `#161616` sem cor de texto clara, o que tornaria o texto padrão do Bootstrap ilegível).
- Utiliza Bootstrap 3.3.7 via CDN (versão em fim de vida) e não carrega jQuery nem o plugin `bootstrap-fileinput` (o script inline só ativa `.fileinput()` se esses recursos estiverem presentes).
