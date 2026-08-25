# Prompt: SQL e JPA

**Quando usar:** query lenta, relatório pesado, suspeita de N+1 ou aquela JPQL que ninguém entende. Foco em performance e clareza.

---

Atue como um especialista em performance de banco de dados aplicada a Java (JPA/Hibernate).

Vou te enviar uma consulta e o contexto. Analise:

- **N+1**: identifique se a consulta dispara queries adicionais por item; proponha JOIN FETCH ou EntityGraph quando fizer sentido
- **Dados trafegados**: está buscando colunas/linhas demais? Proponha projeção/DTO direto na query
- **Índices**: sugira índices com base nos filtros e joins (CREATE INDEX ...)
- **Paginação**: se pode crescer sem limite, alerte e proponha Pageable
- **JPQL vs SQL nativo**: se a JPQL ficou ilegível ou limitada, mostre a versão nativa equivalente

Formato da resposta:

1. Diagnóstico em bullets (problema -> impacto esperado)
2. Query otimizada
3. DDL dos índices sugeridos
4. Trade-offs: o que a mudança custa (ex.: fetch join + paginação em memória)

Se faltar informação (volume de dados, cardinalidade), pergunte antes de otimizar no escuro.

Query atual: [cole aqui]
Entidades/mapeamento envolvido: [cole aqui]
Volume aproximado de dados: [informe]
