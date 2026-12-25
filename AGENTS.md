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
- **Hospedagem:** Cloudflare Pages, com **`public/`** como diretório publicado.
- **Leitores do site:** gestores públicos, secretarias, parceiros institucionais e
  avaliadores de programas de benefício para entidades sem fins lucrativos.

O site existe para abrir diálogo de parceria com o poder público. Cada decisão de
texto ou de código deve ser avaliada por essa régua.

---

## 2. Arquitetura e restrições técnicas

- **Tipo:** site estático. HTML5 semântico + CSS puro. **Zero JavaScript**, zero
  etapa de compilação, zero framework, zero dependência externa.
- **Folha de estilo única:** `public/assets/style.css`, escrita primeiro para celular.
- **Caminhos:** relativos (`assets/...` na raiz publicada, `../assets/...` em
  subpastas).

**Proibido:** servidor contínuo (Node, Python, PHP, Ruby), Docker, banco de dados,
upload para o servidor, e qualquer script, fonte ou folha de estilo carregada de
terceiros.

A última proibição não é preferência estética. O rodapé afirma ao visitante que o
site não carrega conteúdo de terceiros, e o arquivo `_headers` impõe isso pela
política de segurança do navegador. Adicionar um recurso externo quebra as três
coisas ao mesmo tempo: a promessa, a política e o carregamento.

### Só entra em `public/` o que pode ser visto por qualquer pessoa

Tudo o que está em `public/` fica acessível por endereço direto assim que o site
entrar no ar, mesmo sem link apontando para o arquivo. Não basta não citar: quem
souber o caminho abre.

Portanto: **regras, registro de trabalho, rascunho, documento interno e qualquer
mídia sem liberação ficam fora de `public/`.** Em caso de dúvida sobre uma foto ou
um documento, ele fica fora até o responsável liberar.

### O arquivo `public/_headers`

Define política de segurança de conteúdo, HSTS e proteções de cabeçalho. A política
bloqueia por padrão script, imagem externa, fonte externa e envio de formulário.

**Consequência prática:** não use atributo `style="..."` solto no HTML nem etiqueta
`<style>` dentro da página. O navegador os descarta em silêncio, sem erro visível.
Todo estilo vai para `public/assets/style.css`.

O cabeçalho HSTS vale hoje para o domínio e seus subdomínios. Antes de ampliar,
inscrever em lista de pré-carregamento ou alterar essa política, confirme com o
responsável quais subdomínios existem — a inscrição é difícil de desfazer.

---

## 3. Estrutura de arquivos

| Caminho | Função |
|---|---|
| `public/` | **Diretório publicado.** Só o que pode ser público |
| `public/index.html` | Página institucional |
| `public/livro/index.html` | O Mapa da Pele |
| `public/legado/index.html` | Memória de Batista Matos |
| `public/kit/index.html` | Documentos institucionais |
| `public/404.html` | Endereço não encontrado |
| `public/assets/style.css` | Folha de estilo única |
| `public/assets/fotos/` | Fotografias liberadas para publicação |
| `public/_headers` | Segurança e cache no Cloudflare |
| `public/robots.txt`, `public/sitemap.xml` | Orientação a buscadores |
| `AGENTS.md`, `REGISTRO.md`, `CLAUDE.md`, `GEMINI.md` | **Internos.** Fora do ar |
| `MODELO-REGISTRO.md` | **Interno.** Como publicar uma ação comprovada |
| `INVENTARIO-FOTOS.md` | **Interno.** Origem e situação de cada fotografia |

Ao chamar um arquivo com sufixo de versão (`?v=...`), **use o mesmo sufixo para o
mesmo arquivo em todas as páginas**. Sufixos diferentes fazem o navegador guardar
cópias duplicadas do mesmo recurso.

### O sufixo `?v=` e a prévia — conferido em 24/12/2026

**Não remova os sufixos `?v=` do repositório.** No Cloudflare eles funcionam e são
o que força o navegador a buscar a versão nova em vez da guardada em cache.

Existe uma prévia publicada como artefato do Claude, fora do repositório, usada
para o responsável olhar o site antes de aprovar. Nela as imagens com `?v=`
**não carregavam**, enquanto as sem sufixo carregavam. A prévia serve arquivo por
caminho exato.

A correção é na cópia da prévia, nunca no repositório. Quem for regerar a prévia:
copie `public/`, retire `_headers`, `robots.txt` e `sitemap.xml`, troque
`href="pasta/"` por `href="pasta/index.html"` e **retire o sufixo `?v=...` de todo
recurso** — nos HTML e também no `style.css`.

Se um assistente vir imagem faltando na prévia, **o defeito é da prévia, não do
site**. Confira antes servindo `public/` localmente, como descrito na seção 7.

---

## 4. Identidade visual

Definida em variáveis no topo de `public/assets/style.css`. Para mudar a identidade,
mude os valores lá — nunca escreva cor fixa no HTML.

A paleta é o **azulejo de São Luís**: o azul dos azulejos portugueses do centro
histórico, com a telha e o barro como cor de apoio.

| Variável | Valor | Uso |
|---|---|---|
| `--brand` | `#1f6e8c` | Azul azulejo. Botões, links, marca |
| `--brand2` | `#3b8ca8` | Azul de apoio. **Não use em texto pequeno sobre branco** |
| `--sand` | `#9a5e32` | Telha e barro. Rótulos e destaques |
| `--heading` | `#0f4c47` | Títulos |
| `--bg` | `#fafbfd` | Fundo |
| `--card` | `#ffffff` | Superfície elevada |
| `--soft` | `#eff4f7` | Superfície sutil |
| `--line` | `#d8e3e8` | Divisórias |
| `--ink` | `#17211f` | Texto |
| `--ink2` | `#52615e` | Texto secundário |
| `--roxo` | `#6b4a8e` | Só no projeto DES-MANCHAR: filete, rótulo e números |

- **Larguras:** `--max` 1180 px na página institucional, `--max-doc` 820 px em
  `/kit` e no 404, onde a leitura é corrida.
- **Tipografia:** títulos em serifa (Georgia), texto em fonte do sistema,
  endereços de e-mail em fonte monoespaçada. Nenhuma fonte baixada da internet.
- **Modo escuro:** o site é **claro apenas**, por decisão de projeto. O HTML
  declara `color-scheme: light`. Não reintroduza regras de modo escuro, e não peça
  verificação em modo escuro: não existe.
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
(`focus-visible`), `prefers-reduced-motion`, alvo de toque confortável e contraste
de 4,5:1 para texto comum. A referência é a WCAG 2.2, nível AA. Nenhum assistente
declara conformidade: o que se faz é testar e relatar o que foi testado.

---

## 5. Fotografias

Antes de publicar qualquer foto, ela precisa constar do `INVENTARIO-FOTOS.md` com
origem, data, o que mostra, quem aparece e qual a base para o uso.

Três regras que não se discutem:

1. **Nenhuma criança ou adolescente identificável**, em nenhuma página.
2. **Nenhuma pessoa identificável sem autorização registrada.** Enquanto não
   houver autorização, a foto fica fora de `public/`. Recortar a imagem para
   deixar de fora quem aparece é solução aceitável quando o assunto da foto é a
   obra, não a pessoa.
3. **Legenda confere com a fonte.** Antes de escrever "antes" e "depois", compare
   a foto com a página do portfólio de onde ela veio. Semelhança visual não basta:
   duas fotos parecidas podem ser de lugares diferentes.

Fotografia de obra pública mostra o que mudou no território. Não prova que o
Instituto executou a obra, e a legenda não pode sugerir isso.

---

## 6. Regras de texto

### Quatro fundamentos, quatro créditos — decidido em 25/12/2026

A página inicial separa: **legado** (Batista Matos e poder público), **atuação do
Instituto** (só o comprovado), **experiência da rede** (autores, profissionais e outras
organizações) e **projetos** (propostas). Nunca somar um ao outro. O modelo para
publicar ação comprovada está em `MODELO-REGISTRO.md`.

- No texto editorial, escreva **"sem fins lucrativos"**. "Sem fins econômicos" só em
  transcrição literal de documento.
- O legado **inspira** o Instituto. Não escreva que o Instituto o continua ou o executou.
- **Ato legislativo** entra só com número, data e fonte. O site não diz que o IBM
  apresentou minuta, articulou ou é autor. Isso substitui o texto anterior sobre a
  minuta levada às câmaras.
- **Janeiro Roxo 2027** é destaque sazonal. Retirar a faixa `.sazonal` ao fim da campanha.
- Este site não vende o livro, não anuncia preço e não recebe pagamento.

### O enquadramento institucional é o ponto mais sensível do projeto

**Nunca descreva o IBM como hospital, clínica, laboratório, prestador de serviço de
saúde ou instituição de pesquisa científica.** Programas de benefício para entidades
sem fins lucrativos, como o Google para ONGs e o da Microsoft, avaliam a instituição
e a atividade real, e excluem certas categorias. Descrição imprecisa atrapalha a
análise.

O caminho não é maquiar o objeto do Estatuto, que inclui saúde gratuita entre as
finalidades. É descrever com honestidade o que o Instituto faz: educação e
mobilização comunitária.

Pelo mesmo motivo, a nota ao fim dos eixos **não sai da página**:

> O IBM atua por educação e mobilização. Não presta atendimento clínico nem faz
> pesquisa laboratorial.

O termo "Saúde Única" foi retirado do site por decisão do responsável. O eixo
correspondente chama-se **Educação Comunitária e Prevenção**. O termo permanece em
um único lugar: a razão social do Instituto Mearim de Saúde Única e Patrimônio, que
é outra pessoa jurídica e não pode ter o nome alterado.

### Separe o que o Estatuto autoriza do que já foi feito

O Estatuto autoriza abrangência nacional e um conjunto largo de finalidades. Isso é
autorização, não realização. No site, diga onde o Instituto tem sede, o que está em
proposta e o que já aconteceu — cada coisa com seu rótulo.

Vale para parcerias: só chame de parceira a organização cuja relação esteja
formalizada e confirmada pelo responsável.

### Não prometa o que o site não entrega

Enquanto um documento não estiver publicado, a página diz que ele **não está
disponível** e encaminha ao e-mail. Não escreva que relatórios "ficam à disposição"
antes de estarem. Não crie botão que leve a arquivo inexistente nem a página
externa incompleta: quando o destino estiver em construção, diga isso no site.

### O aplicativo DES-MANCHAR e a linha do dispositivo médico

Conferido em 24/12/2026. A **RDC nº 657/2022 da Anvisa** dispõe sobre a
regularização de software como dispositivo médico, e **triagem de sintomas** é um
dos exemplos de software que se enquadram nessa categoria e exigem regularização.

**Consequência para todo texto do projeto:** o aplicativo informa, orienta e
encaminha. **Não pontua, não classifica, não conclui, não analisa foto, não diz
probabilidade e não guarda resposta de saúde do usuário.** Se houver sequência de
perguntas, a tela final é a mesma para todos: procurar a unidade de saúde.

O teste prático, para qualquer assistente que escreva sobre o aplicativo: **a tela
final não muda conforme as respostas.** Nenhum texto do site, de ofício ou de
proposta pode sugerir que o aplicativo avalia, classifica ou indica risco. Orientar
o olhar é educação; avaliar o achado é ato clínico da rede pública.

**Prioridade no aplicativo: decidido em 25/12/2026, até parecer.** A arquitetura de
01/10/2026 prevê orientar a **prioridade** e o **tipo de avaliação**, com um motor de
triagem. O responsável decidiu que o site **não menciona prioridade, triagem nem
classificação** até avaliar a questão com o advogado. A regra acima foi escrita por
assistente, não por advogado, e pode mudar com o parecer. O art. 1º da RDC exclui,
entre outros, software de bem-estar; em que lado o aplicativo cai é o que se pergunta.

### Projeto, livro e aplicativo são coisas diferentes

- **Projeto DES-MANCHAR:** a estratégia inteira, com cinco eixos. É proposta.
- **O Mapa da Pele:** livro publicado, obra dos autores.
- **Aplicativo DES-MANCHAR:** ferramenta em desenvolvimento, três percursos.
- **Recursos complementares:** chatbot, exposição, atividades pedagógicas e
  cartografia social. Em planejamento. O chatbot não é um quarto percurso.

**Exposição:** o responsável informou em 25/12/2026 que a pauta é dele e que pode ser
citada como planejada. Não anunciar data, local nem realização sem confirmação.

"DES-MANCHAR" sozinho é o projeto. Para a ferramenta, escreva "aplicativo".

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
aproximação. O mesmo vale para data de evento: data de arquivo não é data de evento.

**Batista Matos (1975–2021):** jornalista e vereador de São Luís. Nome de registro
João Batista Matos Viana Pereira. Nasceu em São Luís em 1975, estudou em escolas
públicas da capital, foi aprovado para o curso de Comunicação Social da UFMA
(radialismo), foi professor de inglês, trabalhou nas redações de O Estado do
Maranhão e O Imparcial e nas rádios Mirante e FM Esperança. Atuou em movimentos
comunitários do bairro da Alemanha e na defesa da criança. Foi eleito vereador em
2020, tomou posse em 2021 e morreu em 31/03/2021.

**Os autores de O Mapa da Pele**, conforme as orelhas da obra, que é a fonte:
José Leonardo Bastos Júnior é médico formado pela UFMA, atua na rede pública e
privada do Maranhão, com formação complementar em Saúde da Família, Dermatologia,
Gestão Executiva em Saúde e Segurança do Paciente, e estudos junto à Fiocruz e à
FGV; atua na Baixada Maranhense, em Arari, Vitória do Mearim e Penalva; é autor e
coautor de "Hanseníase em tempos de Covid-19: alternativas para uma busca ativa em
Vitória do Mearim – MA", primeiro lugar na Mostra "O Sucesso do Teu SUS, Maranhão"
em 2022, depois reconhecido em âmbito nacional como experiência exitosa do SUS.
Pedro Oliveira Dutra Neto nasceu em Vitória do Mearim, cresceu em Arari, é
graduado em Geografia pela UFMA e pós-graduado em Gestão Ambiental pelo IESF, tem
dezesseis livros publicados e preside a Academia Arariense de Letras, Artes e
Ciências (ALAC).

O portfólio é a fonte da biografia de Batista Matos. Ele é memória institucional, não checagem
independente: o que ele afirma sobre terceiros e sobre resultados de obra entra no
site como relato, com a devida cautela. **Não acrescente fatos biográficos fora
desta lista sem fonte**, e não transforme "aprovado no curso" em "formado", nem
estime duração de atuação que a fonte não traz.

### A página de legado é memória, não campanha

A trajetória de Batista Matos está no site porque explica a origem do Instituto.
Isso pede contenção: nada de placar eleitoral, número de votos, partido, detalhe de
campanha ou linguagem de propaganda. A nota que separa as realizações dele das
ações do Instituto fica **no alto da página**, não no fim.

---

## 7. Como trabalhamos juntos

Dois assistentes atuam neste repositório: **Claude**, pela interface web, e
**Antigravity**, no computador do responsável. O repositório é o único ponto de
encontro. Nenhum dos dois enxerga a sessão do outro.

1. **Nada vai direto para o `main`.** Toda alteração nasce em um ramo com nome
   descritivo em português, como `ajuste-rodape-cnpj`.
2. **Uma proposta de alteração por assunto.** Misturar temas num mesmo ramo torna a
   revisão impossível.
3. **Quem aprova é o responsável**, Leonardo. Nenhum assistente incorpora o próprio
   trabalho ao `main`, publica o site, altera configuração de domínio nem envia
   candidatura a programa de benefício.
4. **Antes de começar:** leia `REGISTRO.md` para saber o que o outro fez por último.
5. **Antes de terminar:** escreva em `REGISTRO.md` o que foi feito, o que ficou
   pendente e o que o outro precisa saber.
6. **Mensagem de commit** em português, no formato `tipo: descrição`, por exemplo
   `fix: corrige endereço do rodapé conforme Cartão CNPJ`.

Fotografia de pessoa não identificada, documento não liberado e dado não confirmado
nunca entram num ramo enviado ao GitHub. Ramo enviado fica acessível a quem tiver o
endereço do repositório, mesmo sem a proposta ser aprovada.

### Verificação local

Não há compilação nem testes automatizados. Para olhar o site:

```
python3 -m http.server 8080 --directory public
```

Confira em tela estreita e larga, teste os links do menu e a navegação por teclado.
O site é claro apenas: não há modo escuro a conferir.

---

## 8. Pendências que dependem de decisão humana

Estas não são tarefas de assistente. Estão aqui para que nenhum dos dois as
"resolva" por conta própria, inventando dado.

- **Cartão CNPJ.** Documento ainda não apresentado. Dele dependem três coisas: o
  endereço do rodapé, a data de abertura e a situação cadastral.
- **Endereço no rodapé.** O site usa o do Estatuto (Rua Dr. Carlos Macieira, 381,
  Caratatiua). Há relato de endereço diferente em base cadastral, não confirmado em
  documento. Vale o do Cartão CNPJ, quando emitido.
- **Datas.** O Estatuto registra constituição em 07/08/2021. Há relato de abertura
  de CNPJ em outra data. São eventos distintos e podem conviver; o site só afirma o
  que estiver em documento.
- **Situação cadastral do CNPJ.** Não verificada em fonte oficial. Base comercial
  não é comprovante, nem para afirmar regularidade nem para afirmar irregularidade.
  Nenhum assistente escreve no site, no registro ou em qualquer texto que o CNPJ
  esteja inapto ou regular sem o comprovante da Receita Federal.
### O estatuto do IBM — lido em 24/12/2026

Documento recebido: **1ª alteração do Estatuto do Instituto Batista Matos**,
assinada em São Luís em **11/01/2025** pela presidente. Confirma dois dados que o
site já usa: **CNPJ 44.417.225/0001-13** e a sede na **Rua Dr. Carlos Macieira,
nº 381, Caratatiua, CEP 65036-645, São Luís – MA**.

| Tema | O que o estatuto diz |
|---|---|
| Órgãos (art. 10) | Assembleia Geral, Diretoria e Conselho Fiscal |
| Diretoria (art. 15) | Órgão de representação: Presidente, Vice-Presidente, Secretário e Tesoureiro |
| Quem representa (art. 16, XIII) | O Presidente representa o Instituto ativa, passiva, em juízo e fora dele |
| Quem assina parceria (art. 16, V) | O Presidente assina convênios e acordos **em conformidade com o Tesoureiro e o Conselho Fiscal** |
| Conta bancária (art. 16, VI) | Movimentada pelo Presidente **junto com** o Tesoureiro |
| Categorias de associado (art. 4) | Fundador, benfeitor, honorário e contribuinte |
| Quem vota e é votado (art. 6, I e § único) | Só fundadores e contribuintes. Benfeitores e honorários **não** |
| Admissão de contribuinte (art. 5) | Ficha cadastral analisada e aprovada pela Diretoria, com número de matrícula |
| Tempo de filiação (art. 30) | Para votar, é preciso estar quite e inscrito como sócio **um ano antes** da convocação da eleição |
| Mandato (art. 28) | Quatro anos, votação direta e secreta, com reeleição |
| Conselho Fiscal (art. 20, §3º) | Três membros; **não podem acumular** outros cargos na administração |
| Diretores de departamento (art. 16, XII) | O Presidente os escolhe em acordo com a Diretoria, apresentando à Assembleia |

**Duas perguntas em aberto, para o responsável e o advogado:**

1. **Essa alteração está registrada?** O art. 40 diz que o estatuto reformado
   "entrará em vigor na data de seu registro nos órgãos competentes". O arquivo
   recebido é texto, sem carimbo de cartório. Sem registro, vale o estatuto anterior.
2. **O art. 30 alcança só o voto ou também a elegibilidade?** O texto fala em
   "exercer o direito de votar". O art. 6º, I trata de "votar e ser votado" como um
   direito só. A leitura decide se há espera de um ano para entrar na Diretoria.

**Objeto estatutário (art. 2º), dois pontos que importam ao enquadramento:**

- O inciso **XIII** cobre editar publicações e difundir atividades educativas e
  científicas. **O livro cabe no objeto do estatuto** — isso ajuda na comprovação
  de experiência prévia.
- Os incisos **IV** (promoção gratuita da saúde) e **XXII** (assistência
  psicossocial e à saúde) são os que mais se parecem com prestação de serviço de
  saúde. São do estatuto e não se maquiam. O site continua descrevendo a atuação
  real, que é educação e mobilização, e a nota ao fim dos eixos continua obrigatória.

- **Representação.** Quem representa o IBM é o Presidente (art. 16, XIII), e quem
  ocupa o cargo depende de ata de eleição e posse registrada, que **ainda não foi
  apresentada**. A 1ª alteração do estatuto foi assinada em 11/01/2025 por
  **Liana Maria Ramalho Ferreira Matos**, como presidente. Isso é o que o documento
  diz; não comprova mandato vigente hoje. O site **não afirma cargo nem mandato de
  ninguém**, e nenhum assistente supõe que Leonardo representa o IBM.
### A presidência mudou e a mudança não está formalizada — 24/12/2026

Informado pelo responsável: **a presidência do IBM já não é de Liana Maria Ramalho
Ferreira Matos**, mas a documentação dessa mudança **ainda não foi atualizada no
CNPJ junto à Receita Federal**.

**Isto é a pendência mais urgente do projeto, e absorve a do Cartão CNPJ**: o
Cartão que for emitido hoje trará o responsável antigo.

São **dois atos distintos**, e é preciso saber quais faltam:

1. **Registro da ata de eleição e posse no Cartório de Registro Civil de Pessoas
   Jurídicas** (art. 121 da Lei nº 6.015/1973). É o registro que dá publicidade e
   torna a nova diretoria oponível a terceiros. Sem ele, perante quem for conferir,
   a diretoria anterior continua sendo a que consta.
2. **Atualização do quadro de administradores na Receita Federal**, que é o que
   muda o nome do responsável no Cartão CNPJ. Normalmente se faz com base na ata
   já registrada.

**Por que trava uma parceria.** O art. 34 da Lei nº 13.019/2014 exige da OSC, entre
os documentos para celebrar parceria, a **cópia da ata de eleição do quadro
dirigente atual** (inciso V) e a **relação nominal atualizada dos dirigentes**
(inciso VI). Sem ata registrada da diretoria vigente, não há como atender a esses
dois incisos. O mesmo vale para programas de benefício, que pedem comprovação de
quem é o representante legal.

**Cuidado que não se atropela:** quadro de administradores desatualizado **não é**
o mesmo que CNPJ inapto ou irregular. A situação cadastral continua não verificada,
e nenhum assistente afirma nada sobre ela sem o comprovante da Receita Federal.

**Efeito no site: nenhum.** O site não nomeia dirigente nem afirma mandato de
ninguém. Essa decisão, que já estava tomada, é o que mantém o site correto apesar
da pendência. **Não mudar isso.**

**Perguntas para o responsável:**

1. A ata de eleição e posse da diretoria atual **existe e está registrada em
   cartório**? Ou falta também o registro, e não só a Receita Federal?
2. Quem compõe a diretoria atual e **qual a data da posse**? Disso depende saber
   quando vence o mandato de quatro anos (art. 28 do estatuto).
3. A 1ª alteração do estatuto, de 11/01/2025, **está registrada**? O art. 40
   condiciona a vigência ao registro.

**Em 24/12/2026 o responsável informou que não sabe afirmar** se a ata da diretoria
atual já está em cartório ou se falta apenas a atualização na Receita Federal. São
três cenários, com esforços muito diferentes: ata registrada (falta só a Receita),
ata existente mas sem registro (falta registrar, conferindo antes edital e quórum
do art. 14), ou nenhuma ata da diretoria atual (é preciso assembleia).

**O caminho para sair da dúvida**, registrado para que nenhum assistente fique
especulando: certidão de inteiro teor ou de breve relato no Cartório de Registro
Civil de Pessoas Jurídicas onde o Instituto está registrado. Ela lista os atos
registrados com data e número, e costuma ser o documento que a Receita exige para
atualizar o quadro de administradores. **Enquanto essa certidão não existir, nenhum
assistente afirma em que cenário o Instituto está.**

- **Art. 39, III da Lei nº 13.019/2014.** Texto vigente, conferido em 24/12/2026:
  fica impedida de celebrar parceria a OSC que "tenha como dirigente membro de
  Poder ou do Ministério Público, ou dirigente de órgão ou entidade da
  administração pública da mesma esfera governamental na qual será celebrado o
  termo de colaboração ou de fomento, estendendo-se a vedação aos respectivos
  cônjuges ou companheiros, bem como parentes em linha reta, colateral ou por
  afinidade, até o segundo grau".
  Duas distinções que importam e que nenhum assistente deve atropelar: a vedação
  alcança **dirigente** de órgão ou entidade pública, não todo servidor público; e
  é limitada à **mesma esfera** em que a parceria será celebrada. Quem é dirigente
  do IBM, se ocupa cargo de direção em administração municipal, e em qual
  município, é questão de fato e de advogado. **Não presuma impedimento nem
  ausência dele**, e não escreva nada no site que afirme cargo de ninguém.
  **Fato informado em 24/12/2026:** nos municípios onde atua — Arari, Vitória do
  Mearim e Penalva — Leonardo é **médico contratado**, não servidor efetivo, e não
  ocupa cargo de direção em nenhuma administração municipal. O texto do art. 39,
  III alcança **dirigente** de órgão ou entidade pública, e não profissional
  contratado; ainda assim, a conclusão é do advogado, e o que falta saber é a forma
  exata de cada contrato e se alguma cláusula ou norma municipal restringe
  participação em organização que celebre parceria com aquele município.
### O arranjo entre o IBM e o Instituto Mearim — leia antes de escrever qualquer texto

Informado pelo responsável em 24/12/2026, e decisivo para o tom de todo o site:

- O **Instituto Mearim de Saúde Única e Patrimônio** é quem **articula** as
  atividades desenvolvidas até aqui. Ainda **não tem CNPJ** e por isso não pode
  firmar nada.
- O **IBM** tem a documentação e é **quem está legalmente habilitado hoje**, mas
  **ainda não tem atuação prática própria**.
- Quando o Mearim se constituir, passará a executar as atividades do projeto, e a
  relação continua.

Três consequências para o texto do site:

1. **Não escreva que o IBM "realiza", "executa" ou "desenvolve" essas ações.** Ele
   participa de ações articuladas pelo Mearim. O site usa "participa de ações
   articuladas com". Atribuir ao IBM atuação que ele ainda não tem é o erro mais
   caro possível aqui: é exatamente o que um avaliador de programa de benefício e
   um parecerista de chamamento público vão checar.
2. **Não dê protagonismo exclusivo ao IBM.** O responsável pediu expressamente que
   o Mearim apareça, ainda que com menos intensidade, por ser quem vai executar.
3. **"Parceria" continua fora** enquanto não houver instrumento. E não há como
   haver: sem CNPJ, o Mearim não é pessoa jurídica e não assina.

- **Experiência prévia — ponto para o advogado.** O art. 33 da Lei nº 13.019/2014
  exige da OSC que celebra a parceria experiência prévia na realização, com
  efetividade, do objeto ou de objeto semelhante. Essa experiência é **da
  organização que assina**, e não se toma emprestada de outra. Como o IBM é quem
  tem CNPJ e o Mearim é quem tem a prática, isso precisa ser enfrentado com
  advogado, e não contornado no texto do site. Duas perguntas para levar a ele: o
  que serve de prova de experiência prévia (relatórios de atividades, publicações,
  declarações e prêmios costumam servir), e se a **atuação em rede** prevista na
  própria lei resolve o caso, com uma OSC celebrante e outra executante não
  celebrante.
- **Situação jurídica do Instituto Mearim — resolvido em 24/12/2026.** Ele **está
  constituído**. Estatuto assinado em Arari – MA em 30/03/2026 e registrado no
  Cartório do 2º Ofício Extrajudicial de Arari, Registro Civil de Pessoas
  Jurídicas, livro A-29, registro nº 2460, protocolo nº 1651, em 29/04/2026.
  Associação civil sem fins econômicos, natureza de OSC, sede provisória em Arari,
  finalidades de saúde pública, educação, cultura, pesquisa científica e
  salvaguarda patrimonial. O que falta é o CNPJ, não a existência jurídica. O card
  do site pode apresentá-lo como associação constituída em 2026.
- **Tempo de existência, e por que o arranjo faz sentido.** Além do CNPJ, as
  parcerias do MROSC exigem tempo mínimo de existência comprovado por cadastro
  ativo no CNPJ (art. 33, V, "a", conferido em 24/12/2026): **um ano** para
  parceria com município, **dois** com estado ou Distrito Federal, **três** com a
  União. Cada ente pode reduzir o prazo por ato específico, se nenhuma organização
  o atingir. (Corrigido: a versão anterior dizia que "cada município fixa o seu".) O Mearim é de 2026. Mesmo com CNPJ amanhã, levaria
  anos para cumprir esse requisito sozinho. O IBM, constituído em 07/08/2021, já
  tem o tempo. **É esse o motivo de fundo do arranjo**, e não só o CNPJ. Vale
  registrar porque é uma razão legítima e explicável a um parecerista.
- **Leonardo preside o Instituto Mearim.** Ele assina o estatuto como Presidente da
  Diretoria Executiva. **Isso não diz nada sobre o IBM**: a pendência de
  representação do IBM, acima, continua aberta. Mas se ele ocupar cargo de direção
  nas duas, isso precisa ser olhado por advogado junto com o art. 39 da Lei
  nº 13.019/2014 e com a política de conflito de interesses que o próprio estatuto
  do Mearim prevê no art. 27. Não presumir impedimento nem ausência dele.
- **CPF no estatuto do Mearim.** O documento registrado traz o CPF do presidente.
  **Esse arquivo não pode ir para `public/`**, nem para o Kit, nem para o
  repositório. Se um dia o estatuto do Mearim for publicado, é preciso versão sem
  dado pessoal. A mesma regra vale para o estatuto do IBM. Conferido em 24/12/2026:
  nenhum CPF está no repositório.
- **A lei de Arari — resolvido em 24/12/2026.** É a **Lei Municipal nº 143, de 25
  de setembro de 2023**, de Arari – MA: "Estabelece Diretrizes para Implementação
  do Programa de Orientação, Conscientização, Prevenção e Combate da Hanseníase no
  município de Arari-MA". Publicada no Diário Oficial do Município, ano XI, nº 184,
  de 28/09/2023, código de busca DOM18428092023, em `arari.ma.gov.br/diario`.
  Sancionada pelo então prefeito Rui Fernandes Ribeiro Filho. O site cita número,
  data e ementa, e **não** põe link: a consulta ao diário não respondeu em 24/12 e
  link quebrado é pior do que citação sem link. Testar o endereço antes de linkar.
  Do art. 2º o site usa só as diretrizes de educação e orientação (incisos II e
  XII) e o dia municipal (art. 6º). As diretrizes de atendimento clínico e de
  criação de serviço de saúde existem na lei, mas são obrigação do município: não
  podem aparecer perto da descrição do que o Instituto faz.
- **Nome do programa: há duas versões.** A lei de 2023 cria o "Programa de
  Orientação, Conscientização, Prevenção e Combate da Hanseníase". A peça de
  divulgação do comitê, de dezembro de 2026, fala em "Programa Municipal de
  Enfrentamento da Hanseníase". O site usa cada nome onde ele aparece e **não
  afirma que são o mesmo programa**. Confirmar com o município.
- **O projeto de lei de São Luís.** O responsável enviou em 24/12/2026 o texto de
  um projeto de lei da Câmara Municipal de São Luís, em papel timbrado da Casa,
  que estabelece diretrizes para a Política Municipal de Orientação,
  Conscientização, Prevenção e Combate à Hanseníase. **A justificativa cita a obra
  "O mapa da pele", nominalmente, com os dois autores.** É o fato mais verificável
  que o site tem. O que falta: **número e ano do projeto**, data de protocolo e
  situação atual na Casa. O arquivo chegou nomeado "PL 05.2026", mas o documento
  não traz número nem data, e nome de arquivo não é número de projeto. Por isso o
  site fala em "projeto de lei" sem número. Com o número e a data, citar.
- **Lei de Arari, link.** A página de leis da Prefeitura respondeu em 25/12/2026 e está
  no site: `arari.ma.gov.br/transparencia/atos-normativos-proprios/leis`.
- **Autoria do projeto de São Luís.** O documento traz o nome do vereador autor.
  O site **não o nomeia**, pela mesma razão das demais menções a parlamentares.
  A autoria é pública e consta do próprio projeto.
- **"Aguarda sanção" em Arari, Vitória do Mearim e Penalva.** O responsável
  informou em 24/12/2026 que nesses três municípios o texto aguarda apenas a sanção
  da prefeitura. **Não entrou no site.** Arari já tem a Lei nº 143/2023 sancionada,
  o que torna a informação ambígua: pode ser um segundo texto, pode ser engano.
  Antes de publicar, é preciso, por município: número do projeto, data da aprovação
  na câmara e situação. "Aprovado, aguardando sanção" é afirmação forte e checável;
  publicá-la errada custa caro.
- **Número do projeto de São Luís — encontrado em 25/12/2026.** É o **Projeto de Lei
  nº 153/2026**, com a mesma ementa do texto recebido, no portal da Câmara. A imprensa
  noticiou aprovação em plenário em 14/12/2026. Turno, sanção e publicação não foram
  confirmados em fonte oficial. Vira "lei" no site só com número e publicação.
- **Nomes de vereadores no site.** O responsável informou que colaborou na lei de
  Arari junto com uma vereadora da época. O site **não nomeia** nenhum parlamentar.
  O Instituto leva o nome de um ex-vereador, e nomear políticos aproxima o texto de
  linguagem de campanha, que as regras de texto proíbem. Além disso, administrações
  e composições de câmara mudam. Só entra nome por decisão expressa do responsável.
- **Minuta levada às câmaras.** Apresentada a vereadores, não protocolada como
  projeto de lei. O site diz isso com todas as letras. Se alguma câmara protocolar,
  o texto muda e passa a citar o número do projeto e a data.
- **Instrumentos com prefeituras.** O site diz que o Instituto fomenta ações em
  Penalva, Vitória do Mearim e Arari. Isso é articulação, não parceria celebrada.
  Se houver termo de fomento, de colaboração ou acordo de cooperação com alguma
  prefeitura, ele muda o texto e entra na seção de transparência.
- **Comitê Gestor de Arari.** Instalado pela Prefeitura em 01/12/2026, conforme o
  responsável e a peça de divulgação do município. Falta o ato que o formalizou
  (decreto, portaria ou lei) e a autorização de uso da imagem das pessoas da foto
  da reunião, que são servidores e representantes convidados. A foto não entrou.
- **Fotografias.** Autoria, data e autorização de uso de imagem, conforme o
  `INVENTARIO-FOTOS.md`.
- **Ficha do livro.** ISBN 978-65-02-02794-3. O impresso tem **um** QR Code, no
  fim do livro, que aponta para `https://livro.omapadapele.com.br/`. O endereço
  está impresso e não muda. Editora: Filos Editora. Conforme o responsável, os
  autores custearam 100% da impressão, sem ajuda externa.
- **Domínio `omapadapele.com.br`.** Comprado por Leonardo, em nome dele, para o
  livro. É domínio dos autores, não do Instituto, e fica fora deste repositório:
  se virar site, precisa de repositório e projeto próprios no Cloudflare. Enquanto
  houver exemplar impresso em circulação, **a renovação do registro é obrigação
  permanente**: o QR Code do livro não pode ser corrigido depois de impresso, e
  domínio vencido pode ser registrado por terceiro.
- **Número de WhatsApp.** Não informado. Enquanto não houver, o site não exibe botão
  de WhatsApp, e a nota de privacidade fala apenas em e-mail.
- **Documentos do Kit.** Estatuto registrado, Cartão CNPJ e Apresentação
  Institucional ainda não existem como arquivo liberado para publicação.
