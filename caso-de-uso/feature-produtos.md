# Caso de uso: endpoint de produtos do zero

Situação real: precisava criar um endpoint REST de cadastro e consulta de produtos num serviço Spring Boot novo. Usei três prompts em sequência e cronometrei o processo. Segue o passo a passo fiel, incluindo onde a IA errou.

## Tempo total: cerca de 25 minutos

Num fluxo manual, a mesma feature costumava levar entre 1h e 1h30 contando testes e revisão mental.

## Passo 1 - Planejamento com o prompt "Nova feature"

Colei o [prompt-feature](../prompts/prompt-feature.md) com a descrição:

> Feature desejada: cadastrar produto (nome, preço, categoria) e buscar por id. Nome deve ser obrigatório e ter no máximo 120 caracteres. Preço obrigatório e positivo.

O copiloto respondeu primeiro com o plano:

- Entidade `Produto` com validações Bean Validation
- `ProdutoRepository` estendendo JpaRepository
- `ProdutoService` com regras e exceção customizada
- `ProdutoRequest` / `ProdutoResponse` como DTOs
- Controller com POST `/produtos` e GET `/produtos/{id}`
- Handler global para traduzir a exceção em 404

Ponto importante: ele perguntou se categoria era texto livre ou entidade separada antes de assumir. Esse tipo de pergunta é o que separa um bom prompt de um prompt vago.

## Passo 2 - Código gerado

Com o plano aprovado, ele gerou as cinco classes completas. Ajustes que fiz na mão (rápidos):

- Padronizei nomes de variáveis pro estilo do time
- Movi a mensagem de erro pra constante, seguindo convenção local

## Passo 3 - Testes com o prompt "Testes unitários"

Colei o [prompt-testes](../prompts/prompt-testes.md) anexando o `ProdutoService`. Ele listou os cenários identificados antes de codar:

- Cadastrar produto válido (feliz)
- Rejeitar nome vazio e nome acima de 120 caracteres (borda)
- Rejeitar preço negativo (borda)
- Buscar produto inexistente lança exceção (exceção)
- Verificar que o repository foi chamado com os dados certos

Gerou 5 testes JUnit 5 + Mockito, todos passando de primeira.

## Passo 4 - Onde a IA ERROU (e o prompt de revisão salvou)

Rodei o [prompt-revisao](../prompts/prompt-revisao.md) no conjunto gerado. Ele achou dois problemas reais:

**Bloqueio:** o service retornava a entidade JPA direto no GET, expondo campos internos. O prompt de feature pedia DTOs, mas na geração ele "esqueceu" no caminho de leitura.

**Melhoria:** o handler global capturava `Exception` genérica, mascarando erros 500 como 400.

Corrigi ambos em poucos minutos com a direção que a própria revisão apontou.

## Resultado

| Etapa | Sem copiloto | Com copiloto |
|---|---|---|
| Estrutura + código | ~45 min | ~10 min |
| Testes | ~20 min | ~5 min |
| Revisão | revisão mental | ~8 min |
| **Total** | **~1h15** | **~25 min** |

## Aprendizados

1. **Prompt específico > prompt genérico**: pedir "separe em camadas e use DTOs" evita 90% dos retrabalhos
2. **IA esquece regras no meio do caminho**: por isso existe o passo de revisão independente
3. **O plano antes do código é ouro**: ler 6 linhas de plano custa segundos e evita gerar coisa errada
