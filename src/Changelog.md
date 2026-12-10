# Changelog · GPT-Eng-God

## [1.1.0] - 2026-12-06

### Adicionado

- Módulo 02: ENG GOD 13 (`02-eng-god-13.md`), com a nova seção 7.5 "Técnicas atuais de redação para o executor". Ela cobre raciocínio nativo, ênfase com motivo, contradições, delimitadores, contexto longo, exemplos, resposta pré-preenchida, agentes e contexto, prefixo estável e casos de teste.
- Módulo 02, seção 11: kit de teste para SYSTEM, AGENTE e template reutilizável, automático no God Mode.
- `AGENTS.md` com guia para agentes e `CLAUDE.md` importando o mesmo arquivo. `AGENTS.md` registra que a versão do método sobe de 1 em 1, sem decimal.

### Alterado

- Módulo 02, seção 7.1: a cobertura de AGENTE inclui o encerramento da exploração e o estado entre janelas de contexto.
- Módulo 02, seção 9: a Auditoria 2 inclui contradição dentro do próprio prompt; a Auditoria 3 confere a calibragem para os modelos atuais.
- Instruções e módulo 20: alinhados às instruções de conta v0.5.0 (tom, tamanho, formato, autorização, pesquisa, Zen357, Versoes/), sem quebra manual de linha. Identidade e aliases passam para ENG GOD 13 / EG13.
- Módulo 00: ativação por "EG13".
- README.md, Leia-me.txt e AGENTS.md: referências ao novo arquivo do módulo 02.
- Textos para copiar: no Fast Prompt, com "só o prompt" ou com prompt entregue em arquivo, vai só o bloco ou o arquivo, sem a versão de leitura (instruções, módulo 20 e módulo 02, seção 11). Corrige duplicação vista no teste de estresse.
- Entrega de prompt: a observação ⓘ única do módulo 02 substitui o rodapé de pontos de atenção do módulo 20 (instruções, módulos 02 e 20).
- Instruções: lista o nome de arquivo de cada módulo, para o GPT achar o módulo citado pelo número.

### Removido

- Módulo 02, seção 6.3: classificação A–H, que repetia TASK/SYSTEM/AGENTE e a profundidade.
- `02-eng-god-12.0.1.md`, substituído pelo `02-eng-god-13.md`.

## [1.0.0] - 2026-10-15

### Adicionado

- Instruções unificadas do GPT em
  `src/instrucoes/ENG-GOD-instrucoes.md`:
  identidade, precedência, roteador R0 a R6,
  resumo de orquestração e regras do
  operador.
- Módulo 00 roteador: tabela de rotas,
  modos, desempate, exemplos e handoff.
- Módulo 01 orquestração: fases internas,
  estado compartilhado, pipelines típicos e
  orquestração de IA como entrega.
- Módulo 02: ENG GOD 12.0.1 (método
  canônico, texto integral).
- Módulo 10: pvn-audit v0.2.0 (variante
  ChatGPT), recuperado do Drive.
- Módulo 11: pvn-release v0.2.0 (variante
  ChatGPT), recuperado do Drive.
- Módulo 20: perfil do operador.
- `src/VERSION`, `src/Leia-me.txt` e este
  changelog.

### Alterado

- README.md: descrição da estrutura e da
  instalação no GPT.
- Módulos 10 e 11: linha "Status" alterada
  de "PROPOSTA. Não ativar sem aprovação."
  para "ATIVO".
