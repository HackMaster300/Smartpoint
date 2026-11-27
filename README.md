# SmartPoint School (site institucional)

Site estático de uma escola de formação em Nampula, Moçambique, com cursos de Excel, Word, PowerPoint e Contabilidade Empresarial, serviços de TI e um curso de Forex indicado como "em breve". Feito em HTML, CSS e JavaScript, sem frameworks.

## Conteúdo da página

Início, vantagens, cursos, quem somos, serviços de TI, depoimentos e contacto. Os botões de inscrição e de orçamento abrem o WhatsApp com uma mensagem pré-preenchida.

## Funcionalidades técnicas

- Ecrã de carregamento, menu móvel, destaque do link activo ao fazer scroll, scroll suave
- Animações de entrada com `IntersectionObserver`
- Design responsivo com variáveis CSS
- Meta tags de descrição e Open Graph (os campos `og:image` e `og:url` ainda têm marcadores `URL_DA_IMAGEM` / `URL_DO_SITE` por preencher)

## Estrutura

```
html/index.html
css/style.css
js/index.js
```

## Executar

Abra `html/index.html` no browser ou sirva a pasta com `python -m http.server`.

## Limitações

- Página estática sem backend nem formulários: o contacto é feito por WhatsApp e email.
- As estatísticas e os depoimentos na página são texto de apresentação e devem ser confirmados antes de uso comercial.
- A fonte Inter está declarada mas não é carregada (usa fonte do sistema).
- Sem testes.

## Licença

MIT. Ver `LICENSE`.
