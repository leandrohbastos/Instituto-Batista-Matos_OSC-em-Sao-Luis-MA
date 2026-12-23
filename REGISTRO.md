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

**Site no ar:** ainda não, e **não deve ir ao ar** antes das pendências de documento
abaixo. Veja a entrada de 23/12 sobre a auditoria.

**Diretório publicado:** `public/`. Tudo fora dele é interno e não vai ao ar. Isso
exige, antes da primeira publicação, mudar no Cloudflare Pages o diretório de saída
de raiz para `public`.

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
- [ ] Apagar no GitHub os ramos `pagina-de-legado` e `lancamento-e-canais`, que
      carregam fotos de pessoas identificáveis retiradas desta revisão
- [ ] Mudar no Cloudflare Pages o diretório de saída para `public`

### Dependem do responsável — não impedem, mas limitam

- [ ] Consultar advogado sobre o art. 39, III da Lei nº 13.019/2014 e demais vedações
- [ ] Consultar contador sobre regularidade cadastral e fiscal
- [ ] Confirmar a natureza da relação com o Instituto Mearim
- [ ] Confirmar a ficha do livro: edição, ISBN, editora e número de QR Codes
- [ ] Informar o número de WhatsApp, se o botão for desejado
- [ ] Produzir os documentos do Kit em arquivo liberado para publicação
- [ ] Decidir prazo de guarda das mensagens, para constar da página de privacidade

### Podem ser feitas por assistente — ainda abertas

Vieram da auditoria independente de 23/12 e **não foram feitas nesta rodada**, que
tratou só da prioridade 0.

- [ ] Contraste: `.eyebrow--brand` usa `--brand2` (#3b8ca8), que dá cerca de 3,8:1
      sobre branco, abaixo dos 4,5:1 de texto comum. Trocar por `--brand` (#1f6e8c)
      e conferir os demais estados
- [ ] Blocos com `.revela` começam invisíveis e só aparecem com a rolagem. Se a
      animação não rodar, o conteúdo some. Garantir que o conteúdo apareça sempre,
      inclusive na impressão
- [ ] Testar em 320, 390, 620, 768, 900 e 1280 px, com zoom de 200%, navegação por
      teclado e leitor de tela. O topo fixo pode encobrir âncora e foco
- [ ] Enxugar a página de legado, que está longa no celular
- [ ] Revisar o menu e os caminhos de contato por público

---

## Histórico

Mais recente primeiro.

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
