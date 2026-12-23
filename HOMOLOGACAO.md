# Checklist de homologação

**Arquivo interno.** Lista do que precisa estar conferido antes de o site ir ao ar.
Quem marca é o responsável, Leonardo. Assistente não marca item que depende de
documento ou de decisão humana.

Atualizado em 23/12/2026, após a revisão de prioridade 0.

---

## Impedem a publicação

- [ ] **Cadastro.** Cartão CNPJ emitido; endereço, data de abertura e situação
      cadastral conciliados com o Estatuto
- [ ] **Representação.** Ata de eleição e posse registrada; quem assina pelo
      Instituto e com quais poderes
- [ ] **Fotografias.** Cada imagem no ar conferida no `INVENTARIO-FOTOS.md`:
      origem, autoria e base de uso. Nenhuma pessoa identificável sem autorização.
      Nenhuma criança ou adolescente identificável
- [ ] **Mídia pendente fora do ar.** Ramos `pagina-de-legado` e
      `lancamento-e-canais` apagados no GitHub
- [ ] **Arquivos internos fora do ar.** Cloudflare Pages apontando para `public`;
      conferir por endereço direto que `AGENTS.md`, `REGISTRO.md`,
      `INVENTARIO-FOTOS.md` e este arquivo não abrem
- [ ] **Aviso de privacidade aprovado.** Prazo de guarda e base legal definidos e
      escritos na página `/privacidade/`
- [ ] **Aprovação expressa de Leonardo** para incorporar ao `main` e publicar

## Conferir antes de divulgar

- [ ] **Atividades e parcerias.** O que o site afirma confere com o que existe;
      relação com o Instituto Mearim definida
- [ ] **Ficha do livro.** Edição, ISBN, editora, créditos e número de QR Codes
- [ ] **Portal do livro.** O que está no ar confere com o que a página promete
- [ ] **E-mail institucional.** Mensagem enviada e recebida, de fora da organização
- [ ] **Instagram do Instituto** abre sem precisar de login
- [ ] **Endereço 404.** Endereço inexistente devolve a página de erro com código
      HTTP 404, não 200
- [ ] **Cabeçalhos.** Política de segurança, HTTPS e TLS conferidos no site no ar

## Técnico — feito nesta revisão

- [x] Sem JavaScript, sem recurso carregado de terceiro, sem atributo `style`
- [x] Todas as imagens com texto alternativo e dimensão declarada
- [x] Nenhuma âncora quebrada, nenhuma imagem faltando
- [x] Sem transbordo horizontal em 390 px e em 1280 px
- [x] Sufixo de versão unificado por recurso
- [x] `robots.txt` e `noindex` coerentes entre si

## Técnico — ainda aberto

- [ ] **Contraste.** `.eyebrow--brand` está em cerca de 3,8:1 sobre branco, abaixo
      do mínimo de 4,5:1 para texto comum
- [ ] **Blocos que começam invisíveis.** `.revela` usa opacidade zero até a
      rolagem. Garantir que o conteúdo apareça sempre, inclusive na impressão
- [ ] **Larguras e zoom.** 320, 390, 620, 768, 900 e 1280 px, com zoom de 200%
- [ ] **Teclado e leitor de tela.** Ordem de navegação, foco visível e topo fixo
      que não encubra âncora nem foco
- [ ] **Aparelho real.** Pelo menos dois, um Android e um iPhone

## Revisão humana

- [ ] Leitura do site inteiro por Leonardo
- [ ] Advogado: art. 39, III e demais vedações da Lei nº 13.019/2014, direito de
      imagem, comunicação de conteúdo histórico-político, publicidade médica
- [ ] Contador: regularidade cadastral e fiscal, obrigações de prestação de contas
