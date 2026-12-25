# Modelo de registro de ação

Interno. Serve para publicar uma ação em `#registros`, na página inicial, quando ela
estiver comprovada. **Nada deste arquivo vai ao ar por si.** O repositório é público:
não escreva aqui nome de pessoa, documento, contato nem pendência de um caso real.

## Quando pode publicar

| Nível | O que existe | O que se faz |
|---|---|---|
| E0 | Relato ou intenção | Não publica como acontecimento |
| E1 | Fonte identificada, papel do IBM incerto | Guarda fora do repositório e pede prova |
| E2 | Ação e papel do IBM comprovados | Publica após aprovação do responsável |
| E3 | E2 com relatório, termo de entrega e autorizações | Publica e entra no portfólio |

Nunca retrodatar documento. Declaração feita hoje sobre fato passado traz a data de hoje.

## Verbo conforme o papel comprovado

- Esteve presente: **participou**.
- Divulgou: **apoiou a divulgação**.
- Cuidou de transporte, espaço ou material: descrever exatamente o que fez.
- **Organizou** ou **realizou**: só com prova de que conduziu a ação.

## Trecho para copiar

Trocar o cartão de `#registros` por esta lista. Um `<li>` por ação, mais recente primeiro.

```html
<ul class="atos">
  <li class="card">
    <p class="situacao situacao--pronto">Ação registrada</p>
    <h4>TÍTULO</h4>
    <p>O QUE OCORREU E COM QUE OBJETIVO.</p>
    <p><b>Papel do Instituto:</b> VERBO E DESCRIÇÃO EXATA.</p>
    <p class="item-meta">DATA · MUNICÍPIO. Organização: QUEM. Fonte: RESUMO DO REGISTRO.</p>
  </li>
</ul>
```
