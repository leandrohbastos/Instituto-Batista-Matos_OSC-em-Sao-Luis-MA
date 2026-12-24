# Regras do Workspace — Instituto Batista Matos

As regras deste projeto foram unificadas em **`AGENTS.md`**, na raiz do repositório,
para que Claude e Antigravity sigam a mesma fonte. Antes havia duas listas quase
iguais, e uma delas ficaria desatualizada.

Leia `../AGENTS.md`. O andamento do trabalho fica em `../REGISTRO.md`.

Este arquivo guarda apenas o que for específico do Antigravity.

## Específico do Antigravity

- **O site fica em `public/`.** É esse o diretório publicado. Arquivos de regra,
  registro e trabalho ficam fora dele, de propósito.
- **Verificação visual local:** `npx --yes serve public` ou
  `python3 -m http.server 8080 --directory public`.
- **Extensões úteis:** `playwright`, para conferir aparência em diferentes tamanhos
  de tela e para checar links. O site é claro apenas: não há modo escuro a conferir.
