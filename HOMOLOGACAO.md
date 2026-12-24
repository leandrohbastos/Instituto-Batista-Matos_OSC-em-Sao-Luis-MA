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
- [ ] **Mídia pendente fora do ar.** Os ramos `pagina-de-legado` e
      `lancamento-e-canais` guardam as fotos retiradas. Leonardo decidiu em
      23/12 mantê-los por enquanto; a decisão volta antes de publicar
- [ ] **Arquivos internos fora do ar.** Cloudflare Pages apontando para `public`;
      conferir por endereço direto que `AGENTS.md`, `REGISTRO.md`,
      `INVENTARIO-FOTOS.md` e este arquivo não abrem
- [ ] **Aviso de privacidade aprovado.** Prazo de guarda e base legal definidos e
      escritos na página `/privacidade/`
- [ ] **Aprovação expressa de Leonardo** para incorporar ao `main` e publicar

## Conferir antes de divulgar

- [ ] **Atividades e parcerias.** O que o site afirma confere com o que existe;
      relação com o Instituto Mearim definida
- [x] **Ficha do livro.** Conferida no miolo e na capa em 23/12: ISBN
      978-65-02-02794-3, Filos Editora, edição custeada pelos autores, um único
      QR Code no fim do livro. Créditos de capa, revisão e ilustração conferidos
- [ ] **Portal do livro.** O que está no ar confere com o que a página promete
- [ ] **E-mail institucional.** Mensagem enviada e recebida, de fora da organização
- [ ] **Instagram do Instituto** abre sem precisar de login
- [ ] **Endereço 404.** Endereço inexistente devolve a página de erro com código
      HTTP 404, não 200
- [ ] **Cabeçalhos.** Política de segurança, HTTPS e TLS conferidos no site no ar

## Técnico — verificado

- [x] Sem JavaScript, sem recurso carregado de terceiro, sem atributo `style`
- [x] Todas as imagens com texto alternativo e dimensão declarada
- [x] Nenhuma âncora quebrada, nenhuma imagem faltando
- [x] Sufixo de versão unificado por recurso
- [x] `robots.txt` e `noindex` coerentes entre si
- [x] **Contraste.** Todo texto renderizado medido contra o fundo real nas seis
      páginas. Nenhuma falha
- [x] **Conteúdo sempre visível.** Blocos que surgem ao rolar aparecem inteiros na
      impressão e onde a animação não roda
- [x] **Larguras.** 320, 390, 620, 768, 900 e 1280 px, sem transbordo horizontal
- [x] **Âncoras.** Nenhuma encoberta pelo cabeçalho, em nenhuma largura
- [x] **Teclado.** Ordem de tabulação na sequência visual, foco visível em todos
      os itens
- [x] **Alvos de toque.** Links isolados com 44 px. Links dentro de frase ficam
      como estão, pela exceção da WCAG 2.2

## Técnico — ainda aberto

- [ ] **Leitor de tela.** Não dá para testar daqui
- [ ] **Aparelho real.** Pelo menos dois, um Android e um iPhone
- [ ] **Zoom de 200% no navegador.** Conferido por largura equivalente, não pelo
      zoom de verdade

## Revisão humana

- [ ] Leitura do site inteiro por Leonardo
- [ ] Advogado: art. 39, III e demais vedações da Lei nº 13.019/2014, direito de
      imagem, comunicação de conteúdo histórico-político, publicidade médica
- [ ] Contador: regularidade cadastral e fiscal, obrigações de prestação de contas
