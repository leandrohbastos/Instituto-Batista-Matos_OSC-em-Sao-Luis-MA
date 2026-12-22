# Regras do Workspace — Instituto Batista Matos

## Arquitetura e Stack
- **Tipo:** Site institucional estático (JAMstack) para **Cloudflare Pages**.
- **Stack:** HTML5 semântico + CSS3 puro (`assets/style.css`) + SVGs/PNGs otimizados. Zero JavaScript, zero build step, zero framework, zero dependências externas.
- **Publicação:** Raiz do repositório (`.`) como diretório de saída no Cloudflare Pages.

## Estrutura de Arquivos
- `index.html` — página única institucional.
- `kit/index.html` — página de documentos institucionais (`/kit/`).
- `assets/style.css` — folha de estilo única (mobile-first, dark mode automático, print CSS).
- `assets/logo-ibm-horizontal.svg` / `assets/logo-ibm-negativa.svg` — logos (light/dark).
- `favicon.svg`, `favicon-32x32.png`, `apple-touch-icon.png`, `og.png` (1200×630) — ícones e Open Graph na raiz.

## Convenções e Restrições
- **Proibido:** servidores contínuos (Node/Python/PHP/Ruby), Docker, bancos locais, upload de arquivos local, CDNs/fontes/scripts de terceiros desnecessários.
- **Caminhos:** relativos (`assets/...` na raiz, `../assets/...` em subpastas) ou absolutos a partir da raiz.
- **Segurança:** manter `_headers` (CSP, HSTS, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`) quando criado; remover metadados/comentários internos antes de deploy.
- **Performance:** manter repo leve (<25 MB), imagens em WebP/SVG/PNG otimizados, ícones SVG inline.
- **Acessibilidade:** preservar `skip-link`, `focus-visible`, `prefers-color-scheme`, `prefers-reduced-motion`, alvos de toque ≥44px e contraste WCAG AA+.

## Verificação Local
- Não há pipeline de build/testes npm. Servir estático localmente para QA visual:
  - `npx --yes serve .` ou `python -m http.server 8080`
- Checar dimensões de assets, links internos/âncoras e headers após deploy no Cloudflare Pages.

## MCPs Recomendados
- `playwright` — QA visual/responsivo (mobile/desktop/dark mode/print) e checagem de links.
- `context7` — apenas se adicionar libs/APIs externas futuramente.
