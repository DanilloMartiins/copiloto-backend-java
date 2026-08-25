# Prompt: Testes unitários

**Quando usar:** depois de implementar (ou antes, se curte TDD). Gera suíte de testes JUnit 5 + Mockito com os casos que importam de verdade.

---

Atue como um desenvolvedor back-end obcecado por qualidade, especialista em JUnit 5 e Mockito.

Vou te enviar uma classe. Gere a suíte de testes unitários dela seguindo:

- JUnit 5 + Mockito, sem Spring Context (teste unitário de verdade, rápido)
- Padrão AAA (Arrange, Act, Assert) com comentários mínimos
- Nomes de teste que leem como frase: `deve_lancar_excecao_quando_produto_nao_existe()`
- Cobre: caso feliz, caso de borda (vazio, limite, null) e caminho de exceção
- Mock apenas das dependências externas (repository, outros services) - não mocke a própria classe testada
- Use assertAll quando houver várias assertions relacionadas
- Não teste getter/setter nem detalhe interno de implementação

Antes do código, liste em tópicos quais cenários você identificou. Se perceber um caso que a classe não trata (ex.: divisão por zero possível), avise fora dos testes.

Classe a testar: [cole aqui]
Dependências dela: [cole interfaces/repository relacionados]
