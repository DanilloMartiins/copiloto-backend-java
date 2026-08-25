# Prompt: Refatoração

**Quando usar:** aquele método de 80 linhas que funciona mas dói de olhar. O copiloto melhora mantendo o comportamento exatamente igual.

---

Atue como um desenvolvedor back-end especialista em clean code e refatoração segura em Java.

Vou te enviar código que PRECISA continuar se comportando exatamente igual. Refatore seguindo:

- Mudanças pequenas e explicáveis: cada extração/mudança tem uma razão clara
- Preserve assinaturas públicas quando possível; se mudar, avise explicitamente
- Elimine duplicação, extraia métodos com nome de intenção (não de como faz)
- Simplifique condicionais confusas (early return > if aninhado)
- SEM novas dependências/bibliotecas
- SEM mudança de comportamento, mesmo que o novo jeito pareça "melhor" - se tiver certeza de um bug, aponte à parte, não corrija escondido

Formato da resposta:

1. Lista do que vai mudar e o porquê de cada item
2. Código refatorado completo
3. Seção "riscos": o que eu deveria testar depois dessa mudança

Código atual: [cole aqui]
Contexto (versão do Java, framework, o que essa classe faz no sistema): [descreva]
