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

**Site no ar:** ainda não. Pronto para publicação no Cloudflare Pages.

**Páginas:** institucional (`/`), livro (`/livro/`), documentos (`/kit/`), erro (`404.html`).

**O que está consolidado:** identidade visual (logo em três versões, paleta,
tipografia), política de segurança no `_headers`, orientação a buscadores,
acessibilidade (link de pular, foco visível, modo escuro, movimento reduzido).

**O que falta para publicar:** ver "Pendências". As quatro primeiras dependem de
documento ou decisão do responsável e nenhum assistente deve resolvê-las sozinho.

---

## Pendências

Marque com `[x]` quando concluir e diga em que entrada do histórico isso aconteceu.

### Dependem do responsável
- [ ] Emitir o Cartão CNPJ e definir o endereço correto do rodapé
- [ ] Confirmar a data de fundação (07/08/2021 do Estatuto × 28/10/2021 da Receita)
- [ ] Verificar a situação cadastral do CNPJ na Receita Federal
- [ ] Consultar advogado sobre o art. 39, III da Lei nº 13.019/2014
- [ ] Informar o número de WhatsApp, se o botão for desejado
- [ ] Produzir os três documentos do Kit em PDF

### Podem ser feitas por assistente
- [x] Trocar o ícone de 32 px — feito, aguardando revisão (23/12, Claude)
- [x] Citar a Lei nº 13.709/2018 na nota de privacidade — idem
- [x] Unificar o sufixo de versão do favicon — idem
- [x] Regerar `og.png` e `apple-touch-icon.png` na paleta azulejo — idem

---

## Histórico

Mais recente primeiro.

### 2026-12-23 · Claude · ícones e privacidade

Ramo `ajustes-icones-e-privacidade`, aguardando revisão.

Achado principal, além do combinado: a identidade foi redesenhada para o azul
azulejo de São Luís, mas `og.png` e `apple-touch-icon.png` ficaram na paleta
verde anterior. São as duas imagens que representam o Instituto fora do site —
a prévia do link no WhatsApp e o ícone na tela inicial do celular. Regeradas.

Fica a regra, agora escrita no `AGENTS.md`: imagem não herda variável de CSS.
Ao mexer na paleta, essas duas precisam ser refeitas à mão.

O favicon passou a usar a marca simplificada, só o anel com o arco. O retrato
tem detalhe demais para 16 px. Decisão de marca, reversível se Leonardo preferir.

### 2026-12-23 · Claude · regras e registro

Primeira leitura do repositório. Criei `AGENTS.md` com as regras do projeto e este
arquivo de registro, mais `CLAUDE.md` e `GEMINI.md`, que só apontam para o
`AGENTS.md`. O `.antigravity/rules.md` passou a apontar para lá também, em vez de
repetir o conteúdo — antes havia duas listas de regras quase iguais, e uma delas
ficaria desatualizada.

Verificações feitas no repositório como estava:

- Nenhuma credencial exposta. O repositório pode ser público sem risco.
- As doze âncoras do menu encontram suas seções. Nenhum link quebrado.
- Nenhum atributo `style` solto, nenhuma etiqueta `<style>` e nenhum JavaScript.
  A política de segurança do `_headers` é compatível com o código atual.

Retirei uma ressalva anterior: eu havia recomendado tirar o "20 capítulos" do site
por não ter como confirmar o número. A página do livro traz o sumário com numeração
de páginas, o que sustenta a afirmação. O número fica.

Não alterei nenhuma página. As três pendências de assistente seguem abertas.
