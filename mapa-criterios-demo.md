# Mapa dos critérios para o demo

**Consulta: 05/12/2026.** Base: trechos/pesos da matriz de aderência, sequência de sete passos da proposta unificada, §10, e especificação do fluxo e das telas. [FATO] O Frila já está publicado; a ficha da [App Store](https://apps.apple.com/br/app/frila-turnos-e-vagas/id6815311991) descreve publicação de turnos, seleção/urgência, exibição de valor e check-in/check-out. [FATO] Os módulos do ConectaDF descritos nas telas são protótipo de HackTech; [INFERÊNCIA] a especificação e as telas documentam o plano de demo, mas não provam que a build atual executa. Não executei o app nem conferi cada tela ao vivo.

**Legenda:** “base publicada” = função descrita para o Frila já no ar; “simulado/protótipo” = nova tela, dado ou regra de demonstração; “não demonstrado” = não consta do percurso atual. Se o componente não rodar de verdade no ensaio, identificá-lo como simulado.

## Eixos temáticos

| Eixo e aderência da matriz | O que o demo deve mostrar para comprovar | Momento no roteiro (4 min) | O que os arquivos atuais mostram / simulação | O que falta |
|---|---|---|---|---|
| **1. IA e tecnologias emergentes — parcial** | C01: entrada de texto, sugestão/sinalização e possibilidade de correção/revisão humana. Uma análise de texto que muda uma decisão é mais demonstrável que chamar um mapa de IA. | Demo, passo 1 (0:50–1:08) | A tela C01 está especificada. A análise só é “real” se modelo ligado gerar resultado ao vivo; a tela prevê etiqueta “Análise simulada”. Dados e vagas são fictícios. | Confirmar execução, taxa/limites de erro e revisão humana; sem isso, dizer “simulação”. |
| **2. Mobilidade, transporte e sustentabilidade — parcial fraco** | Para sustentar o eixo, seria preciso demonstrar função de transporte/deslocamento ou gestão socioambiental. P01 só demonstra distribuição de turnos por região; não basta para provar mobilidade nem Lixo Zero. | Passo 6, painel (2:18–2:31) | P01 mostra totais sintéticos por região e esconde grupos pequenos. O mapa/contagens da especificação são demonstração visual. | Não há no percurso rota, transporte público, redução de deslocamento ou indicador ambiental. Manter como contexto territorial, sem alegação de impacto. |
| **3. Acessibilidade digital, inclusão e diversidade — atende à proposta, não comprova conformidade** | Mostrar áudio com controle, conteúdo correspondente em texto, vídeo Libras, texto simples, informação de acessibilidade do local e fluxo utilizável. | Passos 2–4 (1:08–1:48) | C02, W01/W02 e C05 estão especificadas. Áudio/Libras e perfil sem marcadores são protótipos; cadastro de acessibilidade é informação do contratante, não vistoria. O Frila publicado não comprova esses módulos. | Teste com pessoas com deficiência, teste de teclado/leitor de tela/contraste, conferência do conteúdo em Libras, e validar o alcance dos campos. Não declarar “acessível” sem teste. |
| **4. Geração de emprego e renda via TI — atende** | Mostrar a jornada de publicação → descoberta/aceite de turno → confirmação/check-in/check-out; deixar claro o alcance atual e a meta futura. | Passos 1–5 (0:50–2:18) | Publicação/seleção/urgência, valor da vaga e check-in/check-out constam da ficha do Frila na App Store. Novos estados de pagamento, seleção sem marcadores e perfil do ConectaDF são simulados. A própria ficha diz que acerto do Frila é entre as partes. | Sem resultado comprovado de contratação/renda nem integração pública. Não apresentar o fluxo de pagamento do protótipo como dinheiro efetivamente liberado. |

## Critérios de avaliação

| Critério e peso | Prova visual que o demo deve oferecer | Quando | Estado atual da evidência | Falta |
|---|---|---|---|---|
| **Aderência ao tema e desafios do DF — 20%** | Um turno concreto em bar/restaurante, barreira de acesso e solução centrada em trabalhador do DF. Delimitar eixo 3/4 como núcleo; painel territorial não é prova de transporte. | Problema (0:00–0:27) e passos 3/6 | [FATO] Frila e telas têm foco em turnos do DF. Números de contexto são os já registrados em numeros-contexto-conferidos.md; não recalculados aqui. | Evidência de escuta local e prova de quais eixos são centrais. |
| **Inovação e criatividade — 20%** | Comparar “Frila publicado” com incremento específico: áudio/Libras, conteúdo de acessibilidade e/ou análise de texto. Mostrar um incremento funcionando, não só lista de funções. | Solução (0:27–0:50) e passo 1/3 | [FATO] A especificação diferencia base e módulos. [INFERÊNCIA] Diferencial potencial, sem afirmar ineditismo. Módulos de demo são protótipos. | Comparação de mercado já está em comparacao-originalidade.md, mas não prova novidade. |
| **Viabilidade — 20%** | Fluxo principal que abre sem API externa; um caminho de erro/reserva; rótulos “simulado” e “em validação”. | Demo e transição a impacto (2:31–2:48) | [FATO] Base de app publicada. Integrações SINE/Qualifica DF, certificado validado e pagamento do protótipo não estão comprovados; ver checagem institucional e pagamento. | Ensaio real da build, confirmação dos módulos implementados e prova de recuperação em falha. |
| **Impacto socioeconômico e relevância — 15%** | Linha de base oficial citada com população/período e uma meta de piloto com numerador, denominador e janela. | Problema (contexto) e impacto (2:48–3:25) | Há proposta de métricas em impacto-sem-overclaim.md. Não há resultados do produto; o painel é sintético. | Linha de base própria e teste piloto. Distinguir meta de resultado; não atribuir emprego/renda ao protótipo. |
| **Usabilidade, UX e acessibilidade — 15%** | Fluxo curto legível, tocar e ouvir, alternar Libras/texto, localizar o foco e entender a condição antes de aceitar. | Passos 2–4 (1:08–1:48) | Textos e telas previstos em fluxos/telas-demo.md; não há prova de teste de acessibilidade. | Testes de usabilidade e acessibilidade com pessoas; a especificação não é certificado de WCAG/eMAG. |
| **Pitch e protótipo — 10%** | Percurso contínuo, uma fala por bloco, dado fictício sempre marcado e plano B em vídeo/capturas. | Demo (0:50–2:31), total até 4:00 | Há fluxo de telas e roteiro anterior; especificação não confirma execução da build. O HackTech recebe quatro minutos de apresentação e seis de perguntas conforme regulamento anexado. | Ensaiar com cronômetro, fixar versão do deck/build e testar conexão, áudio e vídeo. |

## Sequência proposta em sete passos

1. C01: texto da vaga e análise (modelo real, se comprovado; senão, simulação).
2. C02/C03: acessibilidade informada, valor separado e regra de cancelamento (camada nova simulada).
3. W01/W02: ouvir a oferta e consultar texto/Libras (camada nova simulada).
4. C05: perfil sem marcadores e confirmação (camada nova simulada).
5. W04/W05: registrar chegada/saída e mostrar estado de pagamento (telas demonstrativas; sem transação real).
6. P01: agregado por região (dados fictícios; sem integração pública).
7. Fecho em slide: horizonte cooperativo e o próximo passo pedido (não é funcionalidade pronta).

**Limite factual:** os textos do fluxo descrevem o que a equipe pretende mostrar. A execução presente do demo não foi verificada nesta pesquisa. Fontes consultadas em 05/12/2026.
