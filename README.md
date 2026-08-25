# Copiloto Back-end Java

![Java](https://img.shields.io/badge/Java-21-orange) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-green) ![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-yellow)

Coleção de prompts que uso no dia a dia pra programar **em par com IA**, focada no trabalho de quem faz back-end com **Java e Spring Boot**.

Projeto inspirado no desafio [My First Copilot](https://github.com/digitalinnovationone/my-first-copilot) da DIO, mas com identidade própria: em vez de modos genéricos, cada prompt resolve uma situação real do dia a dia de back-end.

## A ideia

IA não substitui quem programa — ela acelera. Esses prompts foram escritos pra transformar o copiloto num **par de programação disciplinado**: ele planeja antes de codar, segue as convenções do time, testa o que gera e sabe admitir quando precisa de mais contexto.

## Os prompts

| Prompt | Pra quê serve |
|---|---|
| [Nova feature](prompts/prompt-feature.md) | Criar endpoint/funcionalidade completa seguindo as camadas do Spring |
| [Revisão de código](prompts/prompt-revisao.md) | Segunda opinião sobre código, sem alterar nada |
| [Testes unitários](prompts/prompt-testes.md) | Gerar testes JUnit 5 + Mockito cobrindo bordas e exceções |
| [Refatoração](prompts/prompt-refatoracao.md) | Melhorar código existente mantendo o comportamento |
| [Debug](prompts/prompt-debug.md) | Investigar erro/stacktrace com hipóteses rankeadas |
| [SQL e JPA](prompts/prompt-sql.md) | Revisar queries, caçar N+1 e sugerir índices |

## Como usar

1. Abra o prompt do modo que combina com a tarefa
2. Copie o bloco de texto e cole no seu assistente (GitHub Copilot Chat, Cursor, etc.)
3. Anexe o código/arquivo relacionado junto com o prompt
4. Ajuste o contexto: nome do projeto, versões e convenções do seu time

Dica: os prompts foram escritos pra funcionar bem juntos. Fluxo comum: **nova feature** → **testes unitários** → **revisão de código**.

## Caso de uso real

Quer ver funcionando? Documentei um caso completo em [caso-de-uso/feature-produtos.md](caso-de-uso/feature-produtos.md): um endpoint REST construído do zero usando três prompts em sequência, incluindo onde a IA errou e eu precisei corrigir.
