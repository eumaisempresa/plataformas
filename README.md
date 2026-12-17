# Plataformas EU⁺

Repositório estático publicado em GitHub Pages no domínio `plataformas.eumaisempresa.com.br`. O arquivo `CNAME` da raiz mantém esse domínio.

## Arquitetura pública

- `/` — página inicial com as seis plataformas: Vida, Missão, Gestor, Empreender, Negócio e Executivo.
- `/vida/`, `/missao/`, `/gestor/`, `/empreender/`, `/negocio/`, `/executivo/` — páginas estáticas de apresentação, cada uma com canonical no respectivo caminho do domínio de plataformas.
- `/ferramentas/` — catálogo com acesso direto às aplicações legadas e suas famílias.
- `/ferramentas/<slug>/` — conteúdo completo das aplicações que anteriormente ocupavam a raiz: `agenda`, `avaliacao`, `eumaisvarejo`, `gestaomais`, `mapab2b`, `mapavivodacarreira`, `mestredasredacoes`, `soumais` e `vidaecarreira`.

A árvore `agenda` mantém também `/ferramentas/agenda/index2.html`, uma versão alternativa historicamente distinta. Os caminhos relativos de páginas, scripts e assets dessas aplicações foram preservados; configurações e links absolutos que dependiam do caminho raiz foram atualizados para o prefixo `/ferramentas/` quando necessário.

## Observações de manutenção

- `page.js` na raiz foi preservado sem mover nem excluir. Seu conteúdo depende de globais como `Data`, `UI`, `CrudPage` e `page` que não são definidos no próprio arquivo; não foi encontrada uma página raiz que estabeleça esse contexto. É tratado como possível arquivo órfão e requer confirmação antes de qualquer remoção ou integração.
- O destino dos links EU⁺ Vida em `ferramentas/mestredasredacoes/index.html` agora é `https://plataformas.eumaisempresa.com.br/vida/`.
- As mudanças neste repositório não alteram DNS e não incluem commit ou push.
