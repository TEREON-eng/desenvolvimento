# TEREON X — Estado atual verificável

**Atualização documental 04/12/2026:** quatro listas reais revisadas em conversa e exportadas fora do app, 100 insumos somados, 102 lançamentos, oito PDFs (José Lins Rev04, Orlando Rev02, Ângela e Oscar Rev01), pendências preservadas. [Resultado das quatro listas](RESULTADO-PILOTO-QUATRO-LISTAS-2026-12-04.md). Nenhuma implementação conversacional, gravação no PWA, contratação ou gasto. Não houve nova verificação de CI/deploy/aparelho; evidência histórica de 15/11 preservada. [Consolidado do piloto de 04/12](CONSOLIDADO-PILOTO-CONVERSACIONAL-2026-12-04.md).

**VERIFICAÇÃO SUPERVENIENTE — 15/11/2026:** [Preview de Condutores](https://desenvolvimento-muts-desenvolvimento.tereon-app.workers.dev/x/laboratorios/recomendador-condutores.html) confirmada como acessível pelo [teste HTTP](https://github.com/TEREON-eng/desenvolvimento/actions/runs/43763788601), commit b4165f536dea624cfe90b96fe8b20f53a5541b7a. O Cloudflare Workers Builds e a regressão [46 etapas](https://github.com/TEREON-eng/desenvolvimento/actions/runs/43763788547) concluíram com sucesso. A resposta de `/x/version.json` era **x.0.3.63** e o HTML do recomendador estava presente. A Preview é isolada; **o laboratório utiliza dados simulados e não foi testado em aparelho físico**. As notas antigas de 'Cloudflare não conferido' abaixo descrevem o estado ANTERIOR e ficam superadas por esta evidência.


**Revisão:** 15/11/2026 · **branch:** desenvolvimento · **versão declarada:** X.0.3.63 · **último CI verificado:** [execução verde 43759876132](https://github.com/TEREON-eng/desenvolvimento/actions/runs/43759876132), SHA **5a8027ed6933864ea7a831c2c4c1e91fc460273f**. **Cloudflare e URL da Preview agora verificados; celular físico permanece sem verificação.**

Esta é uma fotografia da evidência disponível, **não** homologação de catálogo, CI, Cloudflare, Android ou compra real.

## Produto no centro
Listas de materiais é a semente. O profissional descreve como sabe; a ferramenta interpreta e sugere; somente a confirmação humana transforma hipóteses em atributos técnicos da ficha. Depois se lança quantidade, unidade e etapa e se compartilha sem alterar a origem. O dia **17/11** é ensaio **restrito e supervisionado**, não lançamento comercial.

## O que está implementado e o que falta
| Área | Código/laboratório | Limitação |
| --- | --- | --- |
| Listas, agrupamentos Por insumo/Por etapa, edição e relatórios | Implementações e testes isolados | Fluxo completo em Android e nuvem entre dispositivos pendente |
| Busca de Condutores | Interpretador determinístico de texto com hipóteses | Não é IA generativa geral; outras famílias sem esse interpretador |
| Tags ?→✓, nome progressivo e Avançar | Código e regressão integral aprovados | UX real em celular não verificada |
| Recomendador de Condutores (LAB, atalho na Home) | Simula candidatos por lista atual → histórico → catálogo, tags editáveis e opções recolhidas; acesso pela Home em X.0.3.63 | Não está integrado à criação das listas nem usa dados reais; depende de deploy e teste no celular |
| Voz pt-BR | Adaptador SpeechRecognition/webkitSpeechRecognition; teste simulado passou | Suporte, microfone real, serviço externo/rede e fallback em Android por validar |
| Fotos | Somente visão futura | Não implementado |
| FT_COND-001 | Estrutura Consolidada | Ficha **Em revisão**; tensão DET-006 opcional e isolação HEPR ou XLPE agregada |
| FT_INFRA-001 | Regras LAB e invalidação de diâmetro condicional corrigida no modal | Fonte do Fichário não alterada; teste Android e homologação pendentes |
| Curvas e outras fichas | Snapshot com seis fichas, nenhuma Oficial | Lacunas de obrigatoriedade/cobertura técnica |
| Compra/Compartilhamento | Quantificação separa identidade técnica, família e unidade comercial; Compras/Completo/Execução | PDF/e-mail/WhatsApp reais não verificados em dispositivo |
| Nuvem e contas | Persistência experimental local/nuvem | Exclusão em aparelho A pode deixar B falsamente “sincronizado”; nunca apagar automaticamente |
| Obras/Diário/Equipes | Laboratórios parciais | Não equivalem a gestão integral homologada |
| Cloudflare | Configuração no repo | URL/SHA/versionamento efetivamente servidos não conferidos nesta revisão |

## CI — fato verificado
[Execução 43759876132](https://github.com/TEREON-eng/desenvolvimento/actions/runs/43759876132), SHA **5a8027ed6933864ea7a831c2c4c1e91fc460273f**, 15/11/2026: **SUCCESS**. Workflow automático: **46 etapas concluídas, zero falhas e zero etapas ignoradas**, incluindo novo teste do atalho mobile, alvos de toque, cache e preservação da estrutura integral do modal aprovado. Não houve execução de navegador físico, medição de layout Android ou deploy Cloudflare neste teste.

## Riscos que bloqueiam aprovação de pedidos reais
1. Saneamento técnico da **fonte das fichas**: Condutores (seção, tensão, formação, isolação, encordoamento, cor, temperatura conforme construção), Eletrodutos/Curvas e itens faltantes.
2. CI completo verde para SHA explícito, preservação do modal e ausência de regressões.
3. Verificação de deploy/versão real e teste de ponta a ponta Android/PWA: texto, voz, tags, Avançar, manual, edição, recarga.
4. PDF/WhatsApp/e-mail e quantificação comercial sem misturar rolos, lances, barras e itens de cor/tensão diferentes.
5. Sincronização entre dois aparelhos e duas contas sem perda ou status enganoso.

## Critério de veracidade
**Decidido ≠ implementado ≠ teste simulado ≠ CI verde ≠ publicado ≠ validado no aparelho ≠ homologado.** Nesta rodada houve um ajuste de invalidação de detalhe dependente no código do modal e adição de recomendador **somente de laboratório**; **não** se alteraram fichas originais, a branch main nem se confirmou deploy. A única integração ao shell do app foi um atalho à página LAB isolada, sem conexão com armazenamento real. Substitua este relatório apenas com nova evidência datada e SHA; não empilhe notas de versões antigas.
