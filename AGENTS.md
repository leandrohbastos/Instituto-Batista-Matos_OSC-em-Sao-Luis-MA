# Instituto Batista Matos — regras do projeto

Fonte única de regras deste repositório. Vale para qualquer assistente que trabalhe
aqui: Claude, Antigravity, Cursor, Codex.

**Não duplique estas regras em outro arquivo.** `CLAUDE.md`, `GEMINI.md` e
`.antigravity/rules.md` apenas apontam para cá. Regra que vale para o projeto
inteiro entra neste arquivo; só o que for específico de uma ferramenta fica no
arquivo dela.

O andamento do trabalho entre os assistentes é registrado em **`REGISTRO.md`**.
Leia-o antes de começar e escreva nele antes de terminar.

---

## 1. O que é este projeto

Site institucional do **Instituto Batista Matos (IBM)**, associação privada sem fins
econômicos sediada em São Luís – MA, enquadrada como organização da sociedade civil
pela Lei nº 13.019/2014.

- **Endereço de produção:** https://institutobm.org.br
- **Hospedagem:** Cloudflare Pages, com a raiz do repositório como diretório publicado.
- **Leitores do site:** gestores públicos, secretarias, parceiros institucionais e
  avaliadores de programas de benefício para entidades sem fins lucrativos.

O site existe para abrir diálogo de parceria com o poder público. Cada decisão de
texto ou de código deve ser avaliada por essa régua.

---

## 2. Arquitetura e restrições técnicas

- **Tipo:** site estático. HTML5 semântico + CSS puro. **Zero JavaScript**, zero
  etapa de compilação, zero framework, zero dependência externa.
- **Folha de estilo única:** `assets/style.css`, escrita primeiro para celular.
- **Caminhos:** relativos (`assets/...` na raiz, `../assets/...` em subpastas) ou
  absolutos a partir da raiz.

**Proibido:** servidor contínuo (Node, Python, PHP, Ruby), Docker, banco de dados,
upload para o servidor, e qualquer script, fonte ou folha de estilo carregada de
terceiros.

A última proibição não é preferência estética. O rodapé afirma ao visitante que o
site não carrega conteúdo de terceiros, e o arquivo `_headers` impõe isso pela
política de segurança do navegador. Adicionar um recurso externo quebra as três
coisas ao mesmo tempo: a promessa, a política e o carregamento.

### O arquivo `_headers`

Define política de segurança de conteúdo, HSTS e proteções de cabeçalho. A política
bloqueia por padrão script, imagem externa, fonte externa e envio de formulário.

**Consequência prática:** não use atributo `style="..."` solto no HTML nem etiqueta
`<style>` dentro da página. O navegador os descarta em silêncio, sem erro visível.
Todo estilo vai para `assets/style.css`.

---

## 3. Estrutura de arquivos

| Caminho | Função |
|---|---|
| `index.html` | Página institucional única |
| `livro/index.html` | O Mapa da Pele |
| `kit/index.html` | Documentos institucionais |
| `404.html` | Endereço não encontrado |
| `assets/style.css` | Folha de estilo única |
| `assets/logo-ibm-horizontal.svg` | Logo sobre fundo claro |
| `assets/logo-ibm-negativa.svg` | Logo sobre fundo escuro |
| `favicon.svg`, `favicon-32x32.png`, `apple-touch-icon.png` | Ícones |
| `og.png` | Prévia do link, 1200×630 |
| `_headers` | Segurança e cache no Cloudflare |
| `robots.txt`, `sitemap.xml` | Orientação a buscadores |

Ao chamar um arquivo com sufixo de versão (`?v=...`), **use o mesmo sufixo em todas
as páginas**. Sufixos diferentes fazem o navegador guardar cópias duplicadas.

---

## 4. Identidade visual

Definida em variáveis no topo de `assets/style.css`. Para mudar a identidade,
mude os valores lá — nunca escreva cor fixa no HTML.

A paleta é o **azulejo de São Luís**: o azul dos azulejos portugueses do centro
histórico, com a telha e o barro como cor de apoio.

| Variável | Valor | Uso |
|---|---|---|
| `--brand` | `#1f6e8c` | Azul azulejo. Botões, links, marca |
| `--brand2` | `#3b8ca8` | Azul de apoio |
| `--sand` | `#9a5e32` | Telha e barro. Rótulos e destaques |
| `--heading` | `#0f4c47` | Títulos |
| `--bg` | `#fafbfd` | Fundo |
| `--card` | `#ffffff` | Superfície elevada |
| `--soft` | `#eff4f7` | Superfície sutil |
| `--line` | `#d8e3e8` | Divisórias |
| `--ink` | `#17211f` | Texto |
| `--ink2` | `#52615e` | Texto secundário |

- **Larguras:** `--max` 1180 px na página institucional, `--max-doc` 820 px em
  `/kit` e no 404, onde a leitura é corrida.
- **Tipografia:** títulos em serifa (Georgia), texto em fonte do sistema,
  endereços de e-mail em fonte monoespaçada. Nenhuma fonte baixada da internet.
- **Modo escuro:** o site é **claro apenas**, por decisão de projeto. O HTML
  declara `color-scheme: light`. Não reintroduza regras de modo escuro sem
  combinar antes.
- **Marca:** retrato em círculo com arco de telha aberto à direita.
  `logo-ibm-horizontal.svg` é a versão em uso. `logo-ibm-negativa.svg` existe
  para fundo escuro e hoje fica oculta.
- **Ícones de interface:** SVG escrito dentro da página, com `aria-hidden="true"`
  quando decorativo. Nenhuma biblioteca de ícones.
- **Ícones do navegador:** `favicon.svg` e os PNG de 16 e 32 px usam a marca
  simplificada, só o anel com o arco, porque o retrato não se lê nesses tamanhos.
  O retrato fica no `apple-touch-icon.png`, a 180 px, e no `og.png`.
- **Prévia do link:** `og.png`, 1200×630. Ao mudar a paleta, **regere também o
  `og.png` e o `apple-touch-icon.png`** — são imagens, não herdam as variáveis do
  CSS, e representam o Instituto fora do site.

**Acessibilidade, a preservar sempre:** link "Pular para o conteúdo", foco visível
(`focus-visible`), `prefers-reduced-motion`, alvo de toque de 44 px no mínimo e
contraste mínimo de 4,5:1 para texto.

## 5. Regras de texto

### O enquadramento institucional é o ponto mais sensível do projeto

**Nunca descreva o IBM como hospital, clínica, laboratório, prestador de serviço de
saúde ou instituição de pesquisa científica.** Programas de benefício para entidades
sem fins lucrativos, como o Google para ONGs e o da Microsoft, excluem essas
categorias. Uma frase mal colocada reprova a candidatura inteira.

Pelo mesmo motivo, a nota ao fim dos eixos **não sai da página**:

> O IBM atua por educação e mobilização. Não presta atendimento clínico nem faz
> pesquisa laboratorial.

O termo "Saúde Única" foi retirado do site por decisão do responsável. O eixo
correspondente chama-se **Educação Comunitária e Prevenção**. O termo permanece em
um único lugar: a razão social do Instituto Mearim de Saúde Única e Patrimônio, que
é outra pessoa jurídica e não pode ter o nome alterado.

### Não prometa o que o site não entrega

Enquanto um documento não estiver publicado, a página diz que ele **não está
disponível** e encaminha ao e-mail. Não escreva que relatórios "ficam à disposição"
antes de estarem. Não crie botão que leve a arquivo inexistente.

### Material educativo sobre hanseníase

Toda menção ao livro ou ao aplicativo carrega o aviso:

> Material educativo. Não faz diagnóstico nem substitui a avaliação do serviço de saúde.

O aplicativo DES-MANCHAR está em desenvolvimento e não é oferecido pelo site.

### Tom

Sóbrio, claro, institucional. Frases curtas, pensadas para leitura em celular. Sem
clichê de campanha ("transformando vidas", "realizando sonhos") e sem exagero
publicitário. A primeira frase de cada seção diz a que ela veio.

### Dados que não se inventam

CNPJ, datas, endereço, nomes e números de lei são verificados na fonte, nunca
estimados. Quando faltar o dado, deixe a lacuna marcada e avise — não preencha com
aproximação.

**Batista Matos (1975–2021):** jornalista e vereador de São Luís. Nasceu em
15/01/1975, formou-se em Rádio e TV pela UFMA, trabalhou na imprensa da capital,
atuou em movimentos comunitários e na defesa da criança, foi eleito vereador em 2020
e morreu em 31/03/2021. O Instituto foi criado por Liana Matos para dar continuidade
a esse trabalho. Não acrescente fatos biográficos fora desta lista sem fonte.

---

## 6. Como trabalhamos juntos

Dois assistentes atuam neste repositório: **Claude**, pela interface web, e
**Antigravity**, no computador do responsável. O repositório é o único ponto de
encontro. Nenhum dos dois enxerga a sessão do outro.

1. **Nada vai direto para o `main`.** Toda alteração nasce em um ramo com nome
   descritivo em português, como `ajuste-rodape-cnpj`.
2. **Uma proposta de alteração por assunto.** Misturar temas num mesmo ramo torna a
   revisão impossível.
3. **Quem aprova é o responsável**, Leonardo. Nenhum assistente incorpora o próprio
   trabalho ao `main`.
4. **Antes de começar:** leia `REGISTRO.md` para saber o que o outro fez por último.
5. **Antes de terminar:** escreva em `REGISTRO.md` o que foi feito, o que ficou
   pendente e o que o outro precisa saber.
6. **Mensagem de commit** em português, no formato `tipo: descrição`, por exemplo
   `fix: corrige endereço do rodapé conforme Cartão CNPJ`.

### Verificação local

Não há compilação nem testes automatizados. Para olhar o site:

```
python3 -m http.server 8080
```

Confira em tela estreita e larga, nos modos claro e escuro, e teste os links do menu.

---

## 7. Pendências que dependem de decisão humana

Estas não são tarefas de assistente. Estão aqui para que nenhum dos dois as
"resolva" por conta própria, inventando dado.

- **Endereço no rodapé.** O site usa o do Estatuto (Rua Dr. Carlos Macieira, 381,
  Caratatiua). A Receita Federal registra outro (Rua Conego Frederico Chaves, 85,
  Alemanha). Vale o do Cartão CNPJ, a ser emitido.
- **Data de fundação.** O site usa 07/08/2021, do Estatuto. A Receita registra
  abertura em 28/10/2021.
- **Situação cadastral do CNPJ.** Bases comerciais indicaram situação INAPTA, não
  confirmada na fonte oficial. CNPJ inapto reprova em qualquer programa de benefício
  e impede parceria pública.
- **Impedimento legal para parceria com São Luís.** O art. 39, III da Lei nº
  13.019/2014 veda parceria quando a organização tem como dirigente quem dirige órgão
  da administração pública da mesma esfera. Questão para advogado. Não afeta parceria
  com o Governo do Estado, que é outra esfera.
- **Número de WhatsApp.** Não informado. Enquanto não houver, o site não exibe botão
  de WhatsApp, e a nota de privacidade fala apenas em e-mail.
- **Documentos do Kit.** Estatuto registrado, Cartão CNPJ e Apresentação
  Institucional ainda não existem como arquivo.
