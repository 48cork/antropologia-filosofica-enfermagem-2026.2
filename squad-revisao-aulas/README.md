# Squad de Revisão — Antropologia Filosófica (Enfermagem) 2026.2

Squad de 6 agentes especializados na revisão das 48 aulas HTML do curso, adaptados ao eixo sociológico
definido em `Plano_Aulas_Antropologia_Filosofica.md`: Marx, Weber, Durkheim, Bourdieu, bioética
(Potter/Jahr/Belmont), Foucault, e a pesquisa empírica própria do docente (quilombolas, Barbacena,
comparação BR/IE/UK).

Esta squad **não substitui** o AIOX Core (`.aiox-core/`) — é uma squad de domínio, específica deste
curso, para revisão de conteúdo pedagógico. Não segue o protocolo de agentes de desenvolvimento
(`@dev`, `@qa` etc.), mas o mesmo espírito de responsabilidade única por agente.

## Os 6 agentes

| # | Agente | Arquivo | Responsabilidade |
|---|--------|---------|-------------------|
| 1 | Conteudista | `agents/conteudista.md` | Cobertura do tema do encontro (Plano_Aulas) + fidelidade à Bibliografia |
| 2 | Revisor Teórico | `agents/revisor-teorico.md` | Precisão conceitual dos autores citados |
| 3 | Revisor de Fluidez | `agents/revisor-fluidez.md` | Elimina clichês de texto gerado por IA, preserva voz autoral |
| 4 | Revisor Pedagógico | `agents/revisor-pedagogico.md` | Linguagem adequada para Enfermagem, não Sociologia/Filosofia |
| 5 | Revisor de Progressão | `agents/revisor-progressao.md` | Arco de complexidade e amarração entre as 48 aulas em conjunto |
| 6 | Aprovador | `agents/aprovador.md` | Veredito final por aula + aplicação de correções pontuais |

## Ordem de execução

Ver `workflow.md` para o pipeline completo. Resumo:

```
Fase A (por aula, em lotes por Bloco temático):
  Conteudista → Revisor Teórico → Revisor de Fluidez → Revisor Pedagógico
  (achados registrados; correções pontuais aplicadas direto no arquivo)
        ↓
Fase B (as 48 aulas em conjunto):
  Revisor de Progressão
        ↓
Fase C (por aula, com todos os achados em mãos):
  Aprovador → veredito PRONTO / PRONTO (corrigido) / PRECISA REVISAR
        ↓
relatorio_final.md
```

## Fontes de verdade usadas pela squad

- `../Plano_Aulas_Antropologia_Filosofica.md` — ementa oficial, títulos de aula por encontro
- `../Bibliografia_Antropologia_Filosofica.md` — única fonte de citação permitida
- `../exemplo_aula_encontro5_aula1.html` — padrão de template validado (CSS, blocos, tom)
- `../aulas/*.html` — as 48 aulas sob revisão

## Regra de correção

Problema pontual (palavra, frase, jargão não explicado, citação fora da bibliografia, clichê de
frase) → **corrigir direto no arquivo**, sem perguntar. Problema estrutural (mudaria a lição de
autor/conceito, exigiria reescrever o texto todo, ou envolve uma escolha de conteúdo do docente) →
**não corrigir sozinho**, marcar aula como PRECISA REVISAR e explicar o motivo no relatório final.
