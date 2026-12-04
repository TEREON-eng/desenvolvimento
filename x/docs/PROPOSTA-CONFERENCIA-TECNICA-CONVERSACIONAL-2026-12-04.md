# TEREON — Conferência técnica conversacional

**04/12/2026 | Proposta de produto solicitada pelo fundador durante a revisão de uma lista real da EE José Lins do Rego (pedido de 27/11). Não implementada.**

## Intenção
Transformar dúvidas, dados imprecisos, deduções e possíveis duplicidades em uma conversa leve, em vez de formulário técnico extenso. O usuário não precisa organizar o levantamento previamente. O TEREON interpreta, propõe e pede confirmação apenas quando necessário.

## Experiência proposta (a validar)
Após digitação, ditado ou revisão de uma lista, oferecer conferência técnica opcional, sem substituir ou alterar o modal aprovado. Apresentar uma pergunta curta por vez ou pequenos grupos de dúvidas relacionadas, com contexto do item e quantidade. Oferecer respostas rápidas, texto livre, corrigir, não sei e responder depois. Mostrar progresso discreto; salvar rascunho e permitir retomar. Agrupar perguntas comuns (ex.: curva dos disjuntores) somente com escopo explícito e exceções por item. Priorizar riscos de compra errada, depois ambiguidades não críticas. Evitar perguntar novamente o que já foi confirmado e permanece válido.

## Regras
Distinguir dado explícito, normalização linguística, hipótese, conflito, pendência e confirmação humana. Nunca tratar hipótese ou ausência de resposta como aceite; preservar entrada original e histórico. Correções explícitas substituem o valor correspondente; alterações invalidam confirmações dependentes quando necessário. Não fundir itens por similaridade nem somar duplicidades sem confirmação. Respeitar ficha, condições e conflitos; não declarar homologação por concluir a conversa. Serviço de Listas continua dono das mutações, compartilhamento continua snapshot. Aplicar CT-01 a CT-16 vigentes; não alterar branch main, catálogo oficial ou dados existentes nesta documentação.

## Casos reais de referência
- Eletroduto flexível corrugado 4 pol.: quantidade originalmente anotada 18 m, corrigida explicitamente pelo fundador para 58 m; material PEAD permanece hipótese até confirmação.
- Unidut cônico 3 pol.: duas linhas de 6 un.; perguntar se total é 12 ou repetição, sem consolidar definitivamente.
- Barramento bifásico para 24 circuitos: perguntar se circuitos ou módulos DIN e corrente nominal.
- Disjuntores: confirmar curva e capacidade de interrupção por grupo compatível, sem trocar 70 A por 63 A automaticamente.
- Terminal 95 mm²: esclarecer construção e tipo de conexão; só consolidar entre etapas se identidade técnica e unidade forem compatíveis e o usuário aceitar.
- Relamã T50: sugerir abraçadeira HellermannTyton, confirmar referência/comprimento quando relevante.

## Aceite futuro
Roteiro curto em celular com lista real; reduzir perguntas redundantes; permitir pular e retornar; nenhuma mutação sem aceite; reabrir sem perder pendências; edição manual sempre disponível; relatório distingue informações confirmadas e pendentes. Testar regressão, persistência e compartilhamento antes de promoção. Primeiro passo: prototipar a conversa com a lista real e avaliar esforço e precisão antes de implementar. Esta proposta não altera contratos vigentes nem representa deploy.
