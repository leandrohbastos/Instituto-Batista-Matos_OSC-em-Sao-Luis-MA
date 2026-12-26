# Registro de trabalho

Canal entre os assistentes que trabalham neste repositório: **Claude**, pela
interface web, e **Antigravity**, no computador do responsável.

Nenhum dos dois enxerga a sessão do outro. Este arquivo é a única memória
compartilhada. Se não estiver escrito aqui, o outro não fica sabendo.

As regras do projeto estão em **`AGENTS.md`**. Este arquivo é só o andamento.

---

## Como usar

**Ao começar:** leia "Estado atual" e "Pendências". Pode haver trabalho recente do
outro que muda o que você ia fazer.

**Ao terminar:** acrescente uma entrada no "Histórico", no topo da lista, e atualize
"Estado atual" e "Pendências" se algo mudou. Escreva para quem não acompanhou:
diga o que mudou e por quê, não como.

**Regra de ouro:** se você tomou uma decisão que o outro poderia desfazer sem saber,
registre o motivo. É isso que evita que um desfaça o trabalho do outro por engano.

---

## Estado atual

**Site no ar:** branch `main` atualizada em 24/12/2026 com `revisao-pos-auditoria`
por autorização expressa de Leonardo. `teste-de-publicacao` foi ignorado e não
entrou em `main`.

**Diretório publicado:** `public/`. Tudo fora dele é interno e não vai ao ar.
**Ação obrigatória no Cloudflare Pages:** confirmar/alterar o diretório de saída
(`Build output directory`) de raiz para `public`.

**Páginas:** institucional (`/`), livro (`/livro/`), memória de Batista Matos
(`/legado/`), documentos (`/kit/`), privacidade (`/privacidade/`) e erro (`404.html`).

**Aparência:** claro apenas. Não existe modo escuro a conferir.

**Consolidado:** identidade visual e paleta azulejo, política de segurança no
`_headers` (sem script, sem recurso de terceiro), orientação a buscadores,
acessibilidade básica (link de pular, foco visível, movimento reduzido).

**Fotografias:** dez no ar, todas do portfólio, todas sem pessoa identificável, com
exceção do retrato do homenageado. A origem e a situação de cada uma estão no
`INVENTARIO-FOTOS.md`, que é interno.

---

## Pendências

Marque com `[x]` quando concluir e diga em que entrada do histórico isso aconteceu.

### Dependem do responsável — impedem a publicação

- [ ] Emitir o Cartão CNPJ. Dele dependem o endereço do rodapé, a data de abertura
      e a situação cadastral
- [ ] Confirmar a representação do Instituto: ata de eleição e posse registrada
- [ ] Liberar ou recusar as fotografias pendentes do `INVENTARIO-FOTOS.md`
- [ ] Decidir sobre os ramos `pagina-de-legado` e `lancamento-e-canais`, que
      carregam fotos de pessoas identificáveis retiradas desta revisão.
      **Em 23/12 Leonardo decidiu mantê-los por enquanto.** Nenhum assistente os
      apaga. Enquanto existirem, essas fotos seguem ao alcance de quem souber o
      endereço do repositório, que é público
- [ ] Mudar no Cloudflare Pages o diretório de saída para `public`

### Dependem do responsável — não impedem, mas limitam

- [ ] Consultar advogado sobre o art. 39, III da Lei nº 13.019/2014 e demais vedações
- [ ] Consultar contador sobre regularidade cadastral e fiscal
- [ ] Confirmar a natureza da relação com o Instituto Mearim
- [x] Ficha do livro: Filos Editora, custeio dos autores (histórico de 2026-12-23)
- [ ] Informar o número de WhatsApp, se o botão for desejado
- [ ] Produzir os documentos do Kit em arquivo liberado para publicação
- [ ] Decidir prazo de guarda das mensagens, para constar da página de privacidade

### Podem ser feitas por assistente — ainda abertas

- [ ] Enxugar a página de legado, que segue longa no celular (prioridade 2)
- [ ] Preparar estrutura estática de iniciativas e notícias com data e situação
      real, quando houver material confiável (prioridade 2)
- [ ] Plano de manutenção: quem aprova publicação, atualiza documentos e revisa
      links (prioridade 2)

### Só dá para testar com o site no ar ou em aparelho real

- [ ] Leitor de tela e dois aparelhos, um Android e um iPhone
- [ ] Código HTTP 404 em endereço inexistente
- [ ] Envio e recebimento do e-mail institucional
- [ ] Cabeçalhos de segurança, HTTPS e TLS no domínio

---

## Histórico

Mais recente primeiro.

### 2026-12-25 · Claude · revisão estratégica em quatro fundamentos

- Ramo **`revisao-estrategica`**, criado sobre `projeto-des-manchar`. **Contém a proposta
  #8**: se esta entrar no `main`, a #8 fica resolvida junto.
- Página inicial: chamada nova, faixa do Janeiro Roxo 2027, seções `#legado`, `#atuacao`
  (com `#registros`) e `#janeiro-roxo`; `#rede` reescrita; transparência com identificação.
- **Retirado de propósito, não recolocar sem prova:** a minuta levada a vereadores, a lista
  de municípios onde foi apresentada e o Comitê Gestor de Arari, cujo ato formal não foi
  localizado.
- Projeto de lei de São Luís agora tem número: 153/2026. Lei de Arari ganhou link testado.
- Livro: sem dados repetidos nem destaque ao custeio. O custeio segue na ficha técnica.
- Legado: retirada a menção a disputas eleitorais; "inspira" no lugar de "dá continuidade".
- "Sem fins lucrativos" em todas as páginas. `style.css?v=20261225b`.
- O relatório de pendências é um documento privado do responsável, fora deste repositório.

### 2026-12-25 · Claude · decisões do responsável sobre o bloco DES-MANCHAR

- **Aplicativo:** nenhuma menção a prioridade até a avaliação com o advogado.
- **Capa do livro na página inicial:** autorizada.
- **Exposição:** pauta de responsabilidade de Leonardo; segue como planejada.
- O texto da prévia já estava assim. Nenhuma página mudou. A proposta #8 aguarda a
  aprovação para entrar no `main`.

### 2026-12-25 · Claude · DES-MANCHAR vira projeto integrado na página inicial

- Ramo **`projeto-des-manchar`**, criado a partir do `main`. Traz também os seis
  commits de documentação que ficaram no `revisao-pos-auditoria` depois do merge.
- Reescrito só o bloco de hanseníase em `#propostas`, conforme a proposta editorial
  de 25/12 enviada pelo responsável: projeto, cinco eixos, livro e aplicativo em
  cartões separados, recursos complementares e território. Âncora `#des-manchar`.
- **Não adotado de propósito:** a frase de que o aplicativo orienta "a prioridade e o
  tipo de avaliação". Ver a divergência registrada no `AGENTS.md`.
- A explicação do aplicativo abre com `<details>`, elemento nativo, sem JavaScript.
- Cor nova `--roxo`, restrita a este projeto.
- Sufixo do `style.css` passou a `?v=20261225` em **todas** as páginas.
- `#rede` não mudou. A situação por município, sugerida na proposta, fica pendente
  dos documentos de cada cidade.

### 2026-12-24 · Claude · conjunto revisado após a avaliação do Gemini

- Reavaliação com foco em educação em saúde, aplicativos, livro, igrejas e
  iniciativa privada: https://claude.ai/artifact/NWe9mVs7ZeWQGQbZF3Epqx
- **Achado que entrou no `AGENTS.md`:** "autoexame direcionado" pode enquadrar o
  DES-MANCHAR como dispositivo médico pela RDC nº 657/2022 da Anvisa, já que
  triagem de sintomas é exemplo citado. A regra registrada é que o aplicativo
  informa e encaminha, sem concluir nada sobre o usuário.
- **Erro meu, corrigido:** eu havia posto igrejas e lideranças comunitárias (T5)
  no canto de maior esforço e menor valor. Está errado. Em janeiro a reunião
  religiosa já existe toda semana, enquanto a escolar não existe. Virou a
  principal frente do mês, desdobrada em E1 (aviso lido no culto) e E2 (roda).
- **Ações novas:** E1, E2, E3 (custeio de impressão pelo comércio local, sem
  contrapartida de marca) e A1 (especificação educativa do aplicativo).
- **Regra de conflito de interesses registrada no documento:** nenhuma empresa
  ligada a dirigente, ao médico articulador ou a familiar seu deve financiar ou
  patrocinar peça do projeto; se ocorrer, exige declaração em ata, sem marca e com
  registro de valor.
- **Lacuna apontada ao responsável:** quantos exemplares do livro há em estoque.
  Limita T3 e parte das frentes.

### 2026-12-24 · Claude · kit de registro de Janeiro Roxo pronto

- Três formulários para imprimir antes de 04/01/2027, conforme o Plano-Mestre:
  lista de presença, termo de entrega de exemplares e autorização de uso de
  imagem. https://claude.ai/artifact/7irb9hYcvZDz2gjh4Z3ZHf
- A **lista de presença** traz a declaração de atuação que separa o papel de autor
  e articulador do contrato de prestação de serviços de saúde com o município.
  Sem ela no papel, uma atividade educativa na rede pode ser lida depois como hora
  contratada ou como atendimento.
- O **termo de entrega** exige carimbo da unidade. Assinatura sozinha prova que
  alguém recebeu; o carimbo prova que uma unidade pública recebeu.
- A **autorização de imagem** é só para maiores de 18 anos, de propósito: a regra
  de nenhuma criança ou adolescente identificável continua valendo.
- **Regra registrada sobre a guarda:** os formulários preenchidos têm dado pessoal
  de terceiros e **nunca entram no repositório**, nem fora de `public/`. O que pode
  ser publicado é o relatório consolidado sem os anexos, com data, local, tipo de
  atividade e número de participantes.
- O modelo do relatório consolidado não foi feito ainda: só faz sentido quando
  houver atividade para relatar.

### 2026-12-24 · Claude · leitura do Plano-Mestre auditado e correção do art. 33

- O responsável enviou o **Plano-Mestre Intermunicipal de Janeiro Roxo 2027**,
  resultado da auditoria externa sobre as treze ações. O arquivo não entrou no
  repositório.
- **Correção no `AGENTS.md`, erro meu:** o prazo mínimo de existência do art. 33
  é 1 ano (município), 2 (estado ou DF), 3 (União), com redução possível por ato
  do ente. O texto anterior dizia que cada município fixava o seu. O Plano-Mestre
  estava certo nesse ponto.
- **Conferido:** governadores eleitos em 2026 tomam posse em **6/1/2027** (EC
  111/2021). Qualquer nota à nova gestão estadual chega num governo de dias.
- Pontos do Plano-Mestre a corrigir antes de derivar os cinco documentos, listados
  na conversa: o Mearim já está constituído (falta só o CNPJ); a Lei Municipal
  nº 143/2023 de Arari não aparece; a formulação do prêmio de 2022 deve seguir a
  da orelha do livro; pedir estoque de insumos clínicos às secretarias aproxima
  do campo assistencial; restos de marcação (`[span_59]`) no texto.

### 2026-12-24 · Claude · conjunto de ações de Janeiro Roxo 2027 para auditoria

- Documento com treze ações possíveis, para o responsável auditar com ChatGPT e
  Gemini: https://claude.ai/artifact/Hau8Nf9XQAgEqvpb7UAEyy
- Códigos T (território), C (comunicação), I (institucional), R (registro), para
  as três auditorias se referirem às mesmas ações. Traz critérios de pontuação e
  método de comparação, para convergirem em vez de cada uma trazer lista nova.
- **Restrição que derruba o óbvio:** janeiro é férias escolares, e o método do
  livro é escolar. Quem trabalha em janeiro são agentes comunitários de saúde,
  equipes de unidade básica e secretarias. Anotar para não propor oficina em
  escola em janeiro.
- **Critério de escolha registrado:** o IBM não tem atuação própria registrada, e
  o art. 33 exige experiência prévia de quem assina. Por isso uma ação pequena com
  lista de presença e foto datada vale mais que três grandes sem registro. A ação
  R1, o relatório, é a recomendação principal.
- O documento repete as regras de atribuição e enquadramento como limite também
  **para o que os auditores propuserem** — inclusive a proibição de triagem,
  exame ou busca ativa de caso, que seria atendimento e cabe ao município.

### 2026-12-24 · Claude · imagens sumidas na prévia: era o sufixo `?v=`

- O responsável relatou que as imagens novas não apareciam na prévia. Eram
  exatamente as seis com sufixo `?v=20261224`: as quatro fotos de lançamento e as
  duas ilustrações do livro. As antigas, sem sufixo, apareciam.
- **Não é defeito do site.** A prévia serve arquivo por caminho exato. No
  Cloudflare o sufixo funciona e é necessário.
- Prévia regerada a partir do estado atual de `public/`, com 43 sufixos removidos
  **apenas na cópia** — incluindo os do `style.css` e dos logotipos. Republicada.
  Conferido antes: três páginas com fotos, nenhuma imagem quebrada, nenhuma
  resposta de erro.
- Regra entrou na seção 3 do `AGENTS.md`, com o procedimento de regeração. **Nenhum
  assistente deve remover sufixo `?v=` do repositório por causa da prévia.**

### 2026-12-24 · Claude · proposta replicável para municípios

- Gerado documento de proposta replicável, para apresentar em São Luís e demais
  municípios: https://claude.ai/artifact/PfnKitY25Bwyaxu5Jietes
- Modelo em quatro etapas — marco legal, programa, material, território — com
  responsável nomeado em cada uma. **As etapas 1 e 2 são do poder público** e
  nenhuma organização de fora as executa. Isso está dito no documento.
- **Argumento registrado para uso geral:** quando perguntarem por que duas
  organizações e não uma, a resposta é que uma tem a prática e a outra tem o tempo
  de existência exigido pelo MROSC. O arranjo existe para cumprir a lei, não para
  contorná-la. É explicável a parecerista e vale dizer antes de ser perguntado.
- O precedente de Arari entrou com **atribuição correta**: a lei e o comitê são
  atos do município; as organizações apresentaram minuta e acompanharam. O
  documento também diz que o percurso de Arari levou três anos.
- São Luís: o ponto de entrada é o projeto de lei que cita o livro. O documento traz
  `[FALTA CONFIRMAR]` no número, data e situação, conforme a regra de não inventar.
- Também gerado, em conversa, um **prompt para organizar as ações de Janeiro Roxo
  2027** em três frentes (território, comunicação, institucional), carregando as
  regras de atribuição IBM/Mearim. Não foi salvo em arquivo.

### 2026-12-24 · Antigravity · merge de `revisao-pos-auditoria` em `main`

- Por autorização expressa do responsável, `origin/revisao-pos-auditoria`
  (`dd0150f`, 35 commits) foi mesclada em `main` (fast-forward) e publicada em
  `origin/main`.
- O ramo `origin/teste-de-publicacao` (`caaa8cd`) foi ignorado conforme
  solicitado e não entrou em produção.
- Auditoria técnica antes do push: 6 páginas HTML em `public/` sem referências
  ou âncoras quebradas, todas as imagens com `alt`/`width`/`height`, zero JS/CDN
  externo, zero segredos ou comentários internos em `public/`, peso total
  `1,07 MB` (maior arquivo `143 KB`).
- **Pendência crítica imediata:** garantir no painel do Cloudflare Pages que o
  **Build output directory** esteja configurado como **`public`** (para não
  expor arquivos internos da raiz e evitar 404).

### 2026-12-24 · Claude · marcador temporário para testar a publicação

- Ramo **`teste-de-publicacao`**, proposta **#7**. Acrescenta ao cabeçalho da
  página inicial um parágrafo `TESTE DE PUBLICAÇÃO · 24/12/2026 10:40` e o estilo
  correspondente, entre comentários `TEMPORÁRIO` no `style.css`.
- **É temporário e precisa ser revertido** assim que o teste terminar. Se outro
  assistente encontrar o marcador no ar sem este registro ter sido fechado,
  pergunte ao responsável antes de remover.
- Serve para descobrir se o Cloudflare está publicando. **Atenção ao diretório
  publicado:** se o projeto ainda apontar para a raiz em vez de `public/`, o
  marcador não vai aparecer, e isso é a resposta do teste, não um erro do código.
- Conferido a 390 px e 1280 px, sem transbordo. Só a página inicial foi tocada.

### 2026-12-24 · Claude · o registro da ata é dúvida declarada, não lacuna

- O responsável informou que **não sabe afirmar** se a ata da diretoria atual já
  está em cartório ou se falta apenas a atualização no CNPJ.
- Entrou no plano de regularização uma seção própria, "A pergunta que decide o
  caminho", com os três cenários e o que falta em cada um.
- **Saída registrada no `AGENTS.md`:** certidão de inteiro teor ou de breve relato
  no cartório de registro civil de pessoas jurídicas. Responde a pergunta e serve
  de documento para a Receita. Até ela existir, nenhum assistente afirma em que
  cenário o Instituto está.

### 2026-12-24 · Claude · plano de regularização (Claude Doc)

- Gerado o documento operacional que o responsável vai enviar à presidência do IBM
  e ao advogado, com o que cabe ao contador:
  https://claude.ai/artifact/TUHBFkBBLBu9B9xgnCBHx1
- Estrutura: tabela geral de 13 itens em quatro ondas, com responsável editável;
  seções por destinatário; desenho do caminho crítico; limites do que se afirma.
- **A regra de ordem que o desenho fixa:** sem ata registrada em cartório, a Receita
  não atualiza o quadro, o Cartão CNPJ sai com o responsável antigo e as certidões
  não servem. Duas frentes correm em paralelo desde já: parecer do advogado e
  levantamento do contador.
- Convive com o documento anterior
  (https://claude.ai/artifact/EYh3Sff888joxaJEnrSd5K), que trata da posição do
  responsável junto às duas instituições. Este é o plano; aquele é o enquadramento.
- Interno. Não entra em `public/` nem no Kit.

### 2026-12-24 · Claude · vínculo nos municípios é de médico contratado

- O responsável precisou: nos três municípios ele é **médico contratado**, não
  servidor efetivo. Anotado no `AGENTS.md`, junto ao art. 39, III.
- O documento de regularização foi ajustado em cinco pontos: a pergunta ao advogado
  passou de "qual é a natureza do vínculo" para "qual a forma exata de cada
  contrato e se há cláusula que restrinja participação em organização parceira".
- **A conclusão continua sendo do advogado.** O texto da lei alcança dirigente de
  órgão público, não profissional contratado, mas nenhum assistente afirma aqui que
  há ou não impedimento.

### 2026-12-24 · Claude · documento de regularização e papéis (Claude Doc)

- Gerado documento para o responsável levar à presidência do IBM, ao advogado e ao
  contador: checklist dos documentos, perguntas por destinatário, como ele se
  apresenta aos municípios e pauta de assembleia única.
  https://claude.ai/artifact/EYh3Sff888joxaJEnrSd5K
- **Fato novo registrado:** o responsável atua como **médico** em Arari, Vitória do
  Mearim e Penalva, sem cargo de direção em administração municipal. Isso importa
  ao art. 39, III da Lei nº 13.019/2014, cuja vedação alcança **dirigente** de
  órgão ou entidade pública. O documento levanta a questão ao advogado e **não
  conclui** por impedimento nem por ausência dele.
- **Regra firmada:** o título de "diretor de projetos do IBM" **não existe antes da
  ata que o cria**. Nenhum texto, do site ou de ofício, pode atribuí-lo antes disso.
  O documento traz duas versões de apresentação, com a ata como divisor.
- O documento é interno, não entra em `public/` nem no Kit. Não há CPF nele.

### 2026-12-24 · Claude · presidência mudou e não está formalizada

- O responsável informou que **a presidência do IBM já não é de Liana Maria
  Ramalho Ferreira Matos**, e que a mudança **não foi atualizada no CNPJ**.
- Registrada no `AGENTS.md` como a pendência mais urgente, com a distinção entre
  os dois atos que faltam (registro da ata em cartório, pelo art. 121 da Lei
  nº 6.015/1973, e atualização do quadro de administradores na Receita Federal).
- **Por que trava parceria:** o art. 34, V e VI da Lei nº 13.019/2014 exige a ata
  de eleição do quadro dirigente **atual** e a relação nominal **atualizada** dos
  dirigentes. Texto conferido em 24/12/2026.
- **O site não precisou mudar.** Como ele não nomeia dirigente nem afirma mandato
  de ninguém, nada no ar ficou incorreto. Essa regra passa a ter um motivo a mais
  para existir: não tocar.
- Anotado também que quadro de administradores desatualizado **não é** CNPJ inapto.
  A situação cadastral continua não verificada.

### 2026-12-24 · Claude · estatuto do IBM lido e resumido no AGENTS

- Recebida a **1ª alteração do Estatuto do IBM**, de 11/01/2025. Resumo da
  governança entrou no `AGENTS.md`, em tabela: órgãos, quem representa, quem
  assina parceria, categorias de associado, tempo de filiação, mandato.
- **Confirma dois dados do site:** o CNPJ 44.417.225/0001-13 e o endereço da sede,
  Rua Dr. Carlos Macieira, 381, Caratatiua. O endereço do rodapé passa a ter
  respaldo em documento, não só em relato. O Cartão CNPJ continua pendente para a
  data de abertura e a situação cadastral.
- **Duas perguntas abertas**, anotadas: se essa alteração está registrada em
  cartório (o art. 40 condiciona a vigência ao registro, e o arquivo recebido é
  texto sem carimbo), e se o art. 30 alcança só o voto ou também a elegibilidade.
- **O objeto do estatuto cobre o livro** (art. 2º, XIII: editar publicações e
  difundir atividades educativas e científicas). Isso serve à comprovação de
  experiência prévia e está anotado.
- O estatuto do IBM **não traz CPF**. Mesmo assim não foi copiado para o
  repositório: é documento interno até o responsável liberar.

### 2026-12-24 · Claude · art. 39, III com o texto conferido

- A pendência do art. 39, III passa a trazer o texto vigente do dispositivo,
  conferido na fonte, com duas distinções que mudam a análise: a vedação alcança
  **dirigente** de órgão ou entidade pública, e não todo servidor; e vale para a
  **mesma esfera** em que a parceria será celebrada.
- Isso não resolve a pendência, resolve o enunciado dela. Continua sendo questão de
  advogado, agora com a pergunta certa: o dirigente do IBM ocupa cargo de direção
  em administração municipal, e em qual município.
- Nenhuma mudança no site. O site continua sem afirmar cargo de ninguém.

### 2026-12-24 · Claude · estatuto do Instituto Mearim conferido

- O responsável enviou o estatuto registrado. **O Instituto Mearim está
  juridicamente constituído**, ao contrário do que eu havia suposto: estatuto de
  30/03/2026, registrado no 2º Ofício Extrajudicial de Arari em 29/04/2026, livro
  A-29, registro nº 2460. Falta o CNPJ, não a existência jurídica.
- O card do Mearim, na seção Atuação em rede, passa a dizer o que ele é:
  associação civil sem fins econômicos constituída em 2026, com atuação em saúde
  pública, educação, cultura e salvaguarda patrimonial.
- **Descoberta que muda o entendimento do arranjo:** o obstáculo de fundo não é só
  o CNPJ, é o **tempo de existência** exigido para parcerias do MROSC, comprovado
  por cadastro ativo no CNPJ. O Mearim é de 2026. O IBM é de 2021. Por isso o IBM
  é quem pode assinar. Anotado no `AGENTS.md`, porque é uma explicação legítima e
  defensável diante de um parecerista.
- **Leonardo assina o estatuto do Mearim como Presidente da Diretoria Executiva.**
  Anotado, com a ressalva de que isso nada diz sobre a representação do IBM, que
  segue pendente, e com o encaminhamento ao advogado caso ele dirija as duas.
- **Alerta de dado pessoal:** o estatuto registrado do Mearim traz o CPF do
  presidente. O arquivo não entrou no repositório e não pode entrar. Conferido:
  não há CPF em nenhum arquivo do repositório.

### 2026-12-24 · Claude · correção de atribuição entre IBM e Instituto Mearim

- O responsável esclareceu o arranjo: o **Instituto Mearim articula** as ações e
  ainda não tem CNPJ; o **IBM tem a documentação** e é quem está legalmente
  habilitado, mas **ainda não tem atuação prática própria**.
- **Isso tornou errado um texto que eu mesmo escrevi hoje de manhã.** Eu havia
  posto "o Instituto fomenta ações de enfrentamento da hanseníase" em Penalva,
  Vitória do Mearim e Arari. Trocado por "o IBM participa de ações de
  enfrentamento da hanseníase articuladas com o Instituto Mearim".
- O card do Instituto Mearim ganhou uma linha dizendo que ele articula as ações no
  território, atendendo ao pedido de que o Mearim não saia do texto.
- Seção nova no `AGENTS.md` com as três regras de atribuição que decorrem disso, e
  com o ponto da **experiência prévia** do art. 33 da Lei nº 13.019/2014, que é
  requisito da organização que assina e não se empresta. Pergunta para o advogado,
  não para assistente.
- Pendência nova: saber se o Instituto Mearim já existe como associação aguardando
  CNPJ ou se ainda não foi constituído. Disso depende o card que o site exibe.

### 2026-12-24 · Claude · o projeto de lei de São Luís cita o livro

- O responsável enviou o texto de um projeto de lei da Câmara Municipal de São
  Luís sobre a Política Municipal de Orientação, Conscientização, Prevenção e
  Combate à Hanseníase. **A justificativa cita "O mapa da pele" nominalmente, com
  os dois autores**, ao defender que o debate chegue às salas de aula.
- Entrou em dois lugares: na seção Atuação em rede, na página inicial, e na página
  do livro, junto da apresentação na UFMA. É o argumento mais forte do site: não é
  o Instituto dizendo que o livro é útil, é um documento legislativo dizendo.
- **Sem número de projeto.** O arquivo veio nomeado "PL 05.2026", mas o documento
  não traz número nem data de protocolo, e nome de arquivo não é número de
  projeto. O site diz "projeto de lei" sem número até a confirmação.
- **O nome do vereador autor não entrou**, pela regra já anotada sobre parlamentares.
- **Não entrou** a informação de que em Arari, Vitória do Mearim e Penalva o texto
  aguarda sanção. Arari já tem a Lei nº 143/2023 sancionada, o que deixa a
  informação ambígua. Pendência aberta no `AGENTS.md`, com o que falta por município.

### 2026-12-24 · Claude · a lei de Arari entra citada

- O responsável enviou o Diário Oficial de Arari. A lei é a **Lei Municipal nº 143,
  de 25 de setembro de 2023**. O site agora cita número, data, ementa e a
  publicação no diário. Deixa de ser "uma lei que existe em Arari" e passa a ser
  algo que um procurador de outra prefeitura confere sozinho.
- Das diretrizes do art. 2º, o site usa as de educação e orientação: incluir o tema
  nas escolas da rede municipal, com ênfase no estigma e no preconceito, e orientar
  a população sobre sinais e sintomas. Mais o dia municipal, do art. 6º.
- **Deixei fora de propósito** as diretrizes de atendimento médico e a criação do
  Serviço de Atenção Integral em Hanseníase, do art. 3º. São obrigações do
  município. Citá-las ao lado do que o Instituto faz aproximaria o IBM da descrição
  de prestador de serviço de saúde, que é o que as regras proíbem.
- **Sem link para o diário.** A consulta ao endereço não respondeu em 24/12.
  Citação sem link é melhor do que link quebrado num site institucional.
- **Duas pendências novas**, no `AGENTS.md`: o nome do programa aparece diferente
  na lei de 2023 e na peça do comitê de 2026, e falta saber o que significou a
  "avaliação" da minuta nas cinco câmaras.

### 2026-12-24 · Claude · a minuta de lei entra em Atuação em rede

- Novo bloco: o Instituto Mearim e o IBM levam a vereadores uma **minuta de lei
  municipal** de enfrentamento da hanseníase, referenciada na legislação já
  aprovada em Arari. Municípios já procurados: São Luís, Raposa, São José de
  Ribamar, Matinha, Viana, Vitória do Mearim e Penalva.
- A nota ao fim do bloco diz que **minuta não é projeto em tramitação** e que cada
  câmara decide se apresenta, altera ou rejeita. Sem isso, um leitor entenderia que
  há sete projetos de lei em andamento, o que não foi afirmado.
- **Confirmado e anotado:** não existe documento formalizando a parceria com o
  Instituto Mearim. O site segue com "junto com".
- **Duas coisas deliberadamente fora:** o número da lei de Arari, que não foi
  informado, e o nome da vereadora que colaborou na lei. Nomear parlamentar num
  site de instituição que leva o nome de um ex-vereador puxa o texto para o terreno
  da campanha, e administrações mudam. Ambas anotadas no `AGENTS.md`.

### 2026-12-24 · Claude · atuação nos municípios entra na página inicial

- A seção **Atuação em rede** ganha o bloco "Onde já há movimento": o Instituto
  fomenta ações de enfrentamento da hanseníase em **Penalva, Vitória do Mearim e
  Arari**, junto com o Instituto Mearim, prefeituras, câmaras e academias de letras.
  Fonte: o responsável, em 24/12/2026.
- Entra o **Comitê Gestor do Programa Municipal de Enfrentamento da Hanseníase**,
  instalado pela Prefeitura de Arari em **1º de dezembro de 2026**. O texto diz
  que a iniciativa e a condução são da administração municipal. É o cuidado que
  separa o que o município fez do que o Instituto fomentou.
- A ficha da proposta deixa de dizer só "proposta aberta" e remete à seção de rede.
- **Escolha de palavra, de propósito:** "junto com", não "em parceria". O
  responsável usou "parceria" ao descrever a relação com o Instituto Mearim, mas
  as regras do projeto pedem instrumento formalizado antes de o site usar o termo.
  Anotado no `AGENTS.md` como pendência, com o que falta.
- A foto da reunião do comitê **não entrou**: são servidores e convidados do
  município, e a autorização informada pelo responsável cobria as fotos dos
  lançamentos, não essa.

### 2026-12-24 · Claude · datas corrigidas e novos fatos do livro

- **Correção de data.** As legendas diziam 4 e 5 de **novembro**. Os materiais dos
  próprios eventos dizem **dezembro**: o cartaz da sessão solene da ALAC marca
  04/12/26, 19h, no Colégio Arariense, e a publicação da Academia Vitoriense de
  12/12 diz "no último dia 5, à noite". Bate com as fotos, que chegaram ao Drive
  em 11 e 12 de dezembro. O responsável havia informado novembro de memória.
- **Nomes completos das instituições**, agora com fonte: Academia Arariense de
  Letras, Artes e Ciências (cartaz) e Academia Vitoriense — Instituto de
  Literatura, História e Geografia, Artes e Ciências (publicação da própria
  academia). O auditório é o Padre Sergio Ielmetti, do Instituto Nossa Senhora de
  Nazaré.
- **São Luís datado.** A 19ª Feira do Livro de São Luís foi de 18 a 27 de setembro
  de 2026, na Praça Maria Aragão, com Humberto de Campos como patrono. A legenda
  diz "setembro de 2026" porque o dia exato do lançamento ainda não foi informado.
- **Entra uma linha nova:** a obra foi apresentada em 25/11/2026 no Diálogos pela
  Baixada, programa da UFMA no campus do Bacanga, com transmissão pela
  universidade. Fonte: o cartaz do programa.
- **Não entrou, e depende do responsável:** a implantação do Comitê Gestor do
  Programa Municipal de Enfrentamento da Hanseníase em Arari. É o fato mais forte
  do conjunto para o diálogo com o poder público, mas antes é preciso saber a data,
  qual o papel do Instituto e dos autores nisso, e se o comitê já está formalizado
  em ato municipal. Enquanto não houver, o site não cita.

### 2026-12-24 · Claude · seção de lançamentos na página do livro

- Entra a seção **Lançamentos** em `/livro/`, com três fotos, uma por cidade, e a
  foto da equipe Saúde dos Jotas em largura cheia. Item novo no menu da página.
- Entra a ilustração da cartografia social, em faixa larga, no fim da Apresentação.
- A página inicial passa a dizer que o livro foi lançado em Arari, em Vitória do
  Mearim e na Feira do Livro de São Luís. Sai do campo da proposta e entra no da
  realização, que é o que um gestor procura.
- A nota ao lado da seção diz que os lançamentos são eventos da autoria da obra e
  das instituições que os sediaram, e que o Instituto não os organizou. Sem isso o
  site estaria se apropriando de evento alheio.
- **Lacunas marcadas:** data do lançamento de São Luís; nome exato da academia de
  letras de Vitória do Mearim; nomes e cargos das pessoas; autoria das fotos.
- O ano dos lançamentos foi lido como 2026, pela edição de 2026 e pela data de
  câmera de uma das fotos de São Luís (20/09/2026). Confirmar com o responsável.
- Armadilha do CSS, anotada: a regra de três colunas tinha sido escrita na consulta
  de mídia que fica no alto do arquivo, antes da regra de uma coluna. Vale a
  última regra do arquivo, não a mais específica. A consulta de mídia precisa vir
  depois do bloco que ela modifica.

### 2026-12-24 · Claude · fotos dos lançamentos e a ilustração de página dupla

- Leonardo enviou 11 fotos de três lançamentos: Vitória do Mearim e Arari, em
  eventos das academias de letras, e São Luís, na Feira do Livro.
- **Correção de um erro meu.** Escrevi aqui que uma das imagens não era do livro,
  porque o PDF do miolo traz a cena da cartografia social em meia página e a
  imagem enviada é bem mais larga. O autor esclareceu em 24/12 que a larga é a da
  edição atual: é arte de página dupla, que nasce alargada e com o centro vazio
  para a dobra do livro não cortar ninguém na montagem. A imagem entra como
  ilustração da obra. Lição: diferença entre o PDF em mãos e o impresso não é
  prova de que a arte não seja do livro — perguntar ao autor antes de concluir.
- Nenhuma foto entrou no repositório. Antes disso faltam: nomes e cargos corretos
  de quem aparece, nome e data de cada evento, autoria de cada fotografia e
  autorização de uso de imagem de cada pessoa identificável.
- Só uma foto traz data na câmera: 20/09/2026, Galaxy S25 Ultra, no grupo da Feira
  do Livro. As demais chegaram sem dados, provavelmente por reenvio em aplicativo.
- A definir com o responsável: os lançamentos são eventos das academias de letras
  e da Feira do Livro, e da autoria do livro. Não são ações do Instituto, e o site
  não pode apresentá-los como tal.

### 2026-12-24 · Claude · troca da ilustração do livro

- **Erro corrigido.** A ilustração da página 10, que entrei ontem, é a mesma arte
  da capa: a capa é esse desenho com o título por cima. A página do livro exibia
  a mesma imagem duas vezes. Leonardo viu e avisou.
- Entra no lugar `ilustracao-capitulo-1.webp`, da página 16: José Bento de perfil
  à janela, na chuva. Sai `ilustracao-abertura-livro.webp`.
- Lição anotada no `INVENTARIO-FOTOS.md`: comparar a ilustração com a capa antes
  de publicar. Semelhança não basta; aqui era identidade.
- Pendente com o responsável: fotografia dele com Pedro Neto. Procurei na pasta do
  Drive com 25 fotos do lançamento de 11/12/2026. **Não há foto só dos dois.** Nas
  duas em que ambos aparecem há mais gente: uma diante do banner, com uma terceira
  pessoa no meio, e a mesa de abertura, com cinco pessoas.
- Três autorizações faltam antes de qualquer uma entrar em `public/` ou na prévia,
  que é pública: a de Pedro Neto, a das demais pessoas retratadas e a do fotógrafo.
  As fotos são de produção profissional, e o crédito de autoria é obrigatório no
  `INVENTARIO-FOTOS.md`. Leonardo autoriza a própria imagem, não a dos outros.
- As fotos **não** foram copiadas para o repositório.

### 2026-12-23 · Claude · prioridade 1 da Rodada 3

Mesmo ramo `revisao-pos-auditoria`. Itens da prioridade 1 que não dependiam de
documento nem de decisão:

- **Primeira dobra.** Subtítulo "Educação, cidadania e desenvolvimento
  comunitário" sob o nome, e uma linha discreta levando ao livro e ao legado,
  que antes só apareciam no rodapé e no meio da página.
- **DES-MANCHAR com ficha própria.** O livro e o aplicativo deixam de ser dois
  parágrafos parecidos. Cada um ganha etiqueta de situação: "Material pronto" e
  "Em desenvolvimento". É a distinção que o site não pode borrar, e era o que a
  auditoria pedia no item 7.
- **Quem pode cooperar.** Entrou na ficha da proposta, remetendo à Lei
  nº 13.019/2014 para a forma de adesão.
- **Card de transparência.** Os dois cards não são mais igualados em altura. O
  botão ficava empurrado para o fim e abria um vão no meio do card.

Não foi feito, de propósito:

- **Sumário recolhível** (sugerido no item 7). O sumário é alvo direto do menu:
  quem clica em "Ver sumário" cairia num bloco fechado. Fica aberto.
- **Imagem de atividade atual na primeira dobra** (item 6). Não existe foto de
  atividade comprovada e autorizada. A auditoria diz que não é obrigatório
  preencher o espaço, e foto de mandato não serve.

Cuidado registrado: a primeira versão deste texto dizia "Nenhuma execução
iniciada até esta data". Era afirmação de ausência sem comprovação, do mesmo tipo
que a auditoria mandou tirar do kit. Trocada antes do commit.

Conferido depois da mudança: contraste em todas as páginas (sem falha), larguras
de 320 a 1280 px (sem transbordo), ordem de tabulação e foco visível, âncoras e
links.

### 2026-12-23 · Claude · domínio do livro registrado

- Leonardo confirmou que comprou `omapadapele.com.br` em nome dele, para o livro.
- Anotado no `AGENTS.md`: é domínio dos autores, não do Instituto, e a renovação
  passa a ser obrigação permanente enquanto houver exemplar impresso.
- Um site do livro, se feito, não entra neste repositório.

### 2026-12-23 · Claude · ilustração de abertura na página do livro

- Entra `public/assets/fotos/ilustracao-abertura-livro.webp`, extraída da página 10
  do miolo (760 px de largura, 119 KB). Leonardo autorizou a capa e essa página.
- Nova classe `.ilustracao` no CSS: retrato, 420 px, porque a `.foto-solo` de
  560 px tomaria a tela inteira no celular.
- A legenda credita Leonardo Bastos e Safyra Bastos. O Instituto não é autor.
- Registrada em `INVENTARIO-FOTOS.md`, em seção própria de ilustrações.
- As demais ilustrações (p. 16 e 32–33) seguem fora, sem pedido do responsável.
- "Obra de autoria independente" vira "Edição custeada pelos autores": a ficha
  catalográfica nomeia a Filos Editora, e as duas frases se contradiziam.

### 2026-12-23 · Claude · QR Code único e leitura do livro

- O responsável enviou o miolo do livro (104 p.; o PDF não entra no repositório).
- Site corrigido: "QR Codes" passa a um só QR Code (6 trechos).
- O QR impresso (p. 103) aponta para `https://livro.omapadapele.com.br/`.
  Esse endereço precisa continuar no ar; o conteúdo pode mudar de hospedagem.
- Resolvido: o responsável informou que a Filos imprimiu e os autores pagaram
  100%; a ficha do site traz a editora e o custeio.
- Pendente: ilustrações do livro no site dependem de aprovação.
- Registro atrasado: o commit 2f2d4ce aplicou as correções de texto da Rodada 3.

### 2026-12-23 · Claude · capa do livro, ISBN e autores

Mesmo ramo `revisao-pos-auditoria`. Leonardo enviou o PDF da capa completa, com
frente, lombada, quarta capa e as duas orelhas. Dali saíram três coisas que o site
não tinha e que estavam na lista de pendências:

- **ISBN: 978-65-02-02794-3**, lido do código de barras, registrado pela CBL. Entra
  na ficha técnica. Continua faltando a editora, ou a confirmação de que é edição
  independente.
- **A capa**, recortada da frente, sem lombada nem orelha, agora abre a página do
  livro.
- **As biografias dos autores**, das orelhas, em uma seção nova.

O achado que mais importa está na orelha direita: Leonardo Bastos é autor e coautor
de um trabalho de busca ativa de hanseníase em Vitória do Mearim que ganhou o
primeiro lugar na Mostra "O Sucesso do Teu SUS, Maranhão" em 2022 e foi depois
reconhecido em âmbito nacional como experiência exitosa do SUS, com a metodologia
incorporada a materiais de formação de Agentes Comunitários de Saúde.

Isso é prova de entrega anterior no exato tema da proposta do Instituto, e não
estava em lugar nenhum do site. Vale mais, para uma secretaria, do que qualquer
descrição de intenção.

### 2026-12-23 · Claude · prioridade 1: acessibilidade, navegação e testes

Mesmo ramo `revisao-pos-auditoria`, acrescentado à proposta #6.

**Contraste.** Medi o contraste de todo texto renderizado contra o fundo real, nas
seis páginas. Uma única falha, a mesma que a auditoria apontou: o rótulo
`.eyebrow--brand` usava o azul de apoio, 3,8:1 sobre branco. Passou para o azul
principal, 5,7:1. Depois da troca, nenhuma falha.

**Conteúdo que podia sumir.** Os blocos com `.revela` partem de opacidade zero e só
aparecem com a rolagem. Se a animação não rodasse, o conteúdo desapareceria em vez
de apenas não se mover. A animação agora vale só para tela, termina mais cedo no
percurso, e há uma regra de impressão que devolve o conteúdo. Conferido: na
impressão a opacidade é 1.

**Topo fixo.** No celular o cabeçalho ocupava de 111 a 153 px — perto de um quinto
do visor, em toda rolagem. Agora ele só gruda no topo a partir de 620 px. Abaixo
disso rola junto com a página, e a volta ao topo fica no rodapé.

**Menu.** De seis itens para quatro: Instituto, Propostas, Transparência, Contato.
Eixos e Rede continuam no site, alcançados pela rolagem. O cabeçalho encolheu de
153 px para 111 px em 390 px de largura.

**Primeira dobra.** O botão principal passou a ser "Propor parceria", que é o que
se espera de um gestor que chega ao site. "Conhecer propostas" ficou em segundo.

**Contato por público.** Três caminhos, cada um com o assunto do e-mail já
preenchido: gestor público ou secretaria, empresa ou escola, documentos
institucionais. Sem formulário, como manda a política de segurança.

**Rodapé.** Lista das outras páginas do site, porque Livro e Legado saíram do menu.

**Alvos de toque.** Link isolado — voltar, ir ao topo, lista de páginas, endereço
de e-mail em linha própria — passou a ter 44 px de altura. Link dentro de frase
ficou como estava: a WCAG 2.2 o excetua, e aumentá-lo quebraria o parágrafo.

**Testes feitos.** Em 320, 390, 620, 768, 900 e 1280 px: nenhum transbordo
horizontal em nenhuma página. Nenhuma âncora encoberta pelo cabeçalho. Ordem de
tabulação na sequência visual, com foco visível em todos os itens. Todos os links
internos, âncoras e imagens resolvem.

**O que não dá para testar daqui:** leitor de tela, aparelho real, código HTTP 404,
envio de e-mail e cabeçalhos no domínio. Estão listados nas pendências.

### 2026-12-23 · Claude · revisão após auditoria independente (prioridade 0)

Ramo `revisao-pos-auditoria`, aguardando revisão. **Substitui as propostas 1 a 5**,
que devem ser fechadas sem incorporar.

Leonardo submeteu o trabalho a uma auditoria independente feita por outra
ferramenta. Ela encontrou coisas que eu não tinha visto, e tinha razão na maior
parte. O que mudou:

**O que eu errei e foi corrigido.** O "antes" da quadra da Alemanha não era a
quadra: era um prédio em ruínas que aparece na mesma página do portfólio. Eu havia
escolhido os pares de fotos pela aparência, sem conferir contra a fonte. A regra
nova está no `AGENTS.md`: semelhança visual não basta.

Também afirmei que Batista Matos se formou em Comunicação Social. O portfólio diz
que ele foi aprovado para o curso. E publiquei uma data de lançamento do livro
deduzida da data dos arquivos, que não é a data do evento.

**Fotografias.** Saíram as que mostram pessoas identificáveis sem autorização
registrada: asfaltamento, saneamento e as três do lançamento. Duas fotos de ponte
foram recortadas para deixar de fora quem passava. Entra o `INVENTARIO-FOTOS.md`,
interno, com origem e situação de cada imagem.

Atenção: as fotos retiradas continuam acessíveis nos ramos `pagina-de-legado` e
`lancamento-e-canais`, já enviados ao GitHub. Ramo enviado fica ao alcance de quem
souber o endereço. Por isso a pendência de apagá-los.

**Separação do que é publicado.** A raiz do repositório era o diretório publicado,
o que colocaria `AGENTS.md`, este registro e qualquer mídia pendente ao alcance de
endereço direto. O site passou para `public/`. Antes de publicar, o Cloudflare
precisa apontar para lá.

**Afirmações sem lastro.** Saíram: "abrangência nacional" (é autorização do
Estatuto, não atuação), "organização parceira" para o Instituto Mearim (relação não
confirmada), o número de votos e a contagem de eleições na página de memória, e a
promessa de material complementar no portal do livro, que está em construção.

**Privacidade.** Havia três avisos diferentes, em três rodapés. Agora há uma página
só, `/privacidade/`, e os rodapés apontam para ela.

**Busca.** O `robots.txt` bloqueava a leitura de `/kit/` e a página pedia `noindex`
ao mesmo tempo. Buscador bloqueado não chega a ler o `noindex`. Ficou só o `noindex`.

**Regras.** O `AGENTS.md` afirmava que o CNPJ estava inapto e tratava o art. 39, III
como impedimento provável. Nenhuma das duas coisas está comprovada; viraram
pendência com instrução expressa de não afirmar nem uma coisa nem outra sem
documento. Também dizia que "uma frase mal colocada reprova a candidatura inteira"
aos programas de benefício — exagero, substituído por orientação de descrever a
atividade com honestidade.

O que ficou de fora: prioridades 1 e 2 da lista de correções, registradas acima nas
pendências de assistente. Nada foi publicado e nada foi incorporado ao `main`.

### 2026-12-23 · Claude · propostas 3, 4 e 5

Três propostas abertas no mesmo dia e **não registradas aqui na época**, o que
contraria a regra do projeto. Registro agora, para o histórico ficar completo:

- `missao-oficial-do-encarte`: missão, visão e valores do portfólio (p. 2) no lugar
  dos textos anteriores.
- `pagina-de-legado`: nova página `/legado/` com a trajetória de Batista Matos e
  onze fotografias do portfólio.
- `lancamento-e-canais`: galeria do lançamento do livro e botões de Instagram nos
  rodapés, inclusive o perfil pessoal do autor.

As três foram revistas pela auditoria e estão substituídas pelo ramo
`revisao-pos-auditoria`. O perfil pessoal saiu dos rodapés institucionais: o perfil
estava privado e misturava comunicação pessoal com a do Instituto.

### 2026-12-23 · Claude · ícones e privacidade

Ramo `ajustes-icones-e-privacidade`. Conteúdo incorporado na revisão acima.

Achado principal: a identidade foi redesenhada para o azul azulejo de São Luís, mas
`og.png` e `apple-touch-icon.png` ficaram na paleta verde anterior. São as duas
imagens que representam o Instituto fora do site. Regeradas.

Fica a regra, agora no `AGENTS.md`: imagem não herda variável de CSS. Ao mexer na
paleta, essas duas precisam ser refeitas à mão.

O favicon passou a usar a marca simplificada, só o anel com o arco. O retrato tem
detalhe demais para 16 px.

### 2026-12-23 · Claude · regras e registro

Primeira leitura do repositório. Criei `AGENTS.md` com as regras do projeto e este
arquivo de registro, mais `CLAUDE.md` e `GEMINI.md`, que só apontam para o
`AGENTS.md`. O `.antigravity/rules.md` passou a apontar para lá também.

Verificações feitas no repositório como estava: nenhuma credencial exposta; as doze
âncoras do menu encontram suas seções; nenhum atributo `style` solto, nenhuma
etiqueta `<style>` e nenhum JavaScript.
