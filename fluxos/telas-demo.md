# ConectaDF: telas da demonstração

**Redação: 05/12/2026.** Especificação tela a tela do percurso descrito em [fluxo-demo.md](fluxo-demo.md). Serve de entrada para desenhar ou gerar as telas. O visual segue o design system do projeto.

Os textos entre aspas são o texto exato da tela. Pessoas, lugares e valores são fictícios.

## Convenções

| Item | Regra |
|---|---|
| Formato | Telas `T`, `C` e `W`: celular, 390 × 844. Tela `P`: página larga, 1440 × 900. |
| Língua | Português do Brasil, em linguagem simples: frase curta, uma ideia por frase, sem sigla sem explicação. |
| Faixa da demo | No topo de toda tela: rótulo "Dados simulados" e o papel em uso. Ver T00. |
| Valores em reais | Sempre com a etiqueta "Ilustrativo" na primeira vez que aparecem na tela. |
| Pagamento | Toda tela com estado de pagamento leva a etiqueta "Fluxo demonstrativo". |
| Regra de cancelamento | Leva a etiqueta "Regra em validação". |
| Estado | Sempre texto e ícone. Nunca só cor. |
| Toque | Área mínima de 48 × 48 px. Uma ação principal por tela, no fim. |
| Som e vídeo | Todo áudio tem o mesmo conteúdo em texto. Todo vídeo tem o mesmo conteúdo em texto. |

## Inventário

| Código | Tela | Papel | Módulo | Prioridade |
|---|---|---|---|---|
| T00 | Entrada da demo | Moldura | — | P0 |
| C01 | Nova vaga: texto verificado | Quem contrata | 2. Pedido verificado | P0 |
| C02 | Como é o local | Quem contrata | 4. Vaga acessível | P0 |
| C03 | Valor aberto e cancelamento | Quem contrata | 1. Valor aberto; 5. Pagamento | P0 |
| C04 | Vaga publicada | Quem contrata | 5. Pagamento | P0 |
| W01 | Oferta com áudio | Quem trabalha | 1. Valor aberto; 4. Vaga acessível | P0 |
| W02 | Regras do turno e aceite | Quem trabalha | 4. Vaga acessível; 7. Recusar sem punição | P0 |
| W03 | Aceite registrado | Quem trabalha | 7. Recusar sem punição | P0 |
| C05 | Perfil sem marcadores | Quem contrata | 3. Perfil sem marcadores | P0 |
| W04 | Chegada e saída | Quem trabalha | 5. Pagamento | P0 |
| W05 | Pagamento com estados | Quem trabalha | 5. Pagamento | P0 |
| P01 | Painel por região | Público | 6. Painel agregado | P0 |

Os estados P1 de cada tela estão listados dentro dela.

---

## T00 — Entrada da demo

**Objetivo:** dizer que os dados são simulados e escolher o papel.

**Conteúdo, de cima para baixo**

1. Marca ConectaDF.
2. Frase: "Turnos em bares e restaurantes do DF. Com valor aberto e acesso para todos."
3. Botão: "Sou quem contrata".
4. Botão: "Sou quem trabalha".
5. Link: "Ver o painel público".
6. Nota: "Demonstração para o HackTech. Pessoas, lugares e valores são fictícios."

**Faixa da demo, presente daqui em diante**

- Rótulo: "Dados simulados".
- Papel: "Vendo como quem contrata", "Vendo como quem trabalha" ou "Painel público". Texto com ícone.
- A faixa tem visual diferente do produto. Ela não rola com a página.

---

## C01 — Nova vaga: texto verificado

**Objetivo:** mostrar o modelo de linguagem sinalizando um trecho discriminatório antes da publicação.

**Conteúdo**

1. Título: "Nova vaga". Passo: "Passo 1 de 3".
2. Campo "Descreva a vaga". Ajuda: "Diga o que a pessoa vai fazer, o dia e o horário."
3. Texto de exemplo, já no campo: "Procuro garçom com boa aparência para sábado à noite, das 18h às 23h."
4. Botão: "Verificar texto".

**Estados**

| Estado | O que aparece | Prioridade |
|---|---|---|
| Inicial | Campo com o texto de exemplo e o botão "Verificar texto". | P0 |
| Analisando | "Lendo o texto…" no lugar do botão. Dura até dois segundos. | P0 |
| Trecho sinalizado | Ver abaixo. | P0 |
| Corrigido | Ver abaixo. | P0 |
| Nada a corrigir | "Nada a corrigir neste texto." e o botão "Continuar". | P1 |
| Mais de um trecho | Um cartão por trecho. O botão "Continuar" só liga quando todos forem resolvidos. | P1 |
| Em dúvida | "Não temos certeza sobre este texto. Uma pessoa revisa antes de publicar." A vaga fica em rascunho. | P1 |
| Análise indisponível | "A análise não rodou agora. Uma pessoa revisa o texto antes de publicar." | P1 |
| Revisão pedida | "Revisão pedida. Uma pessoa responde a você. A vaga fica em rascunho até lá." | P1 |

**Estado "Trecho sinalizado"**

- No texto, o trecho "com boa aparência" fica marcado com fundo, sublinhado e ícone de alerta.
- Cartão abaixo do campo:
  - Título: "Um trecho precisa mudar".
  - Texto: "“Boa aparência” pode excluir pessoas pela aparência. A lei proíbe discriminação no acesso ao trabalho (Lei 9.029/1995). Descreva o que a pessoa vai fazer."
  - Sugestão: "com experiência em atendimento de salão".
  - Botão: "Usar sugestão".
  - Botão secundário: "Editar o texto".
  - Link: "Pedir revisão de uma pessoa".
- Etiqueta do cartão: "Análise feita por modelo de linguagem".
- O botão "Continuar" fica desligado, com o motivo: "Corrija o trecho para continuar."

Se o modelo não rodar ao vivo, a etiqueta muda para "Análise simulada". O resto da tela é igual.

**Estado "Corrigido"**

- Texto no campo: "Procuro garçom com experiência em atendimento de salão para sábado à noite, das 18h às 23h."
- Confirmação: "Texto pronto."
- Bloco "O que entendemos da vaga":
  - "Função: garçom ou garçonete"
  - "Dia: sábado, 12 de dezembro"
  - "Horário: das 18h às 23h"
  - "Acessibilidade do local: o texto não informa. Você informa no próximo passo."
- Botão: "Continuar".

**Leitor de tela:** ao sinalizar, o foco vai para o título do cartão. O trecho marcado é anunciado como "trecho sinalizado: com boa aparência".

---

## C02 — Como é o local

**Objetivo:** quem contrata informa a acessibilidade do local. Quem trabalha vê isso antes de aceitar.

**Conteúdo**

1. Título: "Como é o local". Passo: "Passo 2 de 3".
2. Ajuda: "Quem vai trabalhar vê estas informações antes de aceitar."
3. Grupo "Entrada", uma opção: "No nível da rua" · "Com rampa" · "Com degrau".
4. Grupo "Banheiro", uma opção: "Acessível" · "Sem adaptação".
5. Grupo "Comunicação", opcional: "Alguém da equipe se comunica em Libras".
6. Opção separada: "Não sei informar".
7. Nota: "Você informa. O ConectaDF não vistoria o local."
8. Botão: "Continuar".

**Na demo:** marcar "Com degrau" e "Acessível".

**Estados**

| Estado | O que aparece | Prioridade |
|---|---|---|
| Preenchido | As opções marcadas, com ícone de marcado além da cor. | P0 |
| "Não sei informar" | As outras opções desligam. A vaga sai com "Acessibilidade não informada". | P1 |

O campo não é obrigatório. Vaga sem essa informação conta como "não informada" na taxa do painel.

---

## C03 — Valor aberto e cancelamento

**Objetivo:** mostrar a conta em linhas separadas e a regra de cancelamento antes de contratar. É a tela mais importante do lado de quem contrata.

**Conteúdo**

1. Título: "Confira a conta". Passo: "Passo 3 de 3".
2. Campo "Valor da diária": "R$ 150,00". Ajuda: "Você define o valor."
3. Cartão da conta, com a etiqueta "Ilustrativo":

| Linha | Valor | Texto de apoio |
|---|---|---|
| "Diária de quem trabalha" | "R$ 150,00" | "Vai inteira para a pessoa." |
| "Taxa do aplicativo" | "R$ 15,00" | "Paga por você. Não sai da diária." |
| "Total que você paga" | "R$ 165,00" | — |

4. Bloco "Se você cancelar", com a etiqueta "Regra em validação":
   - "Até 24 horas antes: sem custo."
   - "Com menos de 24 horas: metade da diária."
   - "Com menos de 2 horas: a diária inteira."
5. Bloco "Pagamento", com a etiqueta "Fluxo demonstrativo": "O valor fica reservado ao publicar. É liberado depois da saída confirmada. As condições reais dependem do contrato com o provedor de pagamento."
6. Botão: "Publicar vaga".

**Hierarquia:** a linha "Diária de quem trabalha" e o total são os maiores números da tela. A taxa aparece em linha própria, com o mesmo destaque de texto das outras.

**Estados**

| Estado | O que aparece | Prioridade |
|---|---|---|
| Preenchido | Como acima. | P0 |
| Valor vazio ou zero | Botão desligado, com o motivo: "Informe o valor da diária." | P2 |

O aplicativo não mostra piso nem bloqueia valor.

---

## C04 — Vaga publicada

**Objetivo:** confirmar a publicação e mostrar o primeiro estado do pagamento.

**Conteúdo**

1. Confirmação: "Vaga publicada".
2. Resumo: "Garçom ou garçonete · sábado, 12 de dezembro · das 18h às 23h · R$ 150,00".
3. Linha de acessibilidade: "Entrada com degrau · Banheiro acessível".
4. Estado do pagamento: "Reservado", com a etiqueta "Fluxo demonstrativo". Texto: "R$ 165,00 reservados."
5. Texto: "Avisamos quem trabalha com atendimento de salão a até 15 km."
6. Atalho da demo: "Ver como quem trabalha".

---

## W01 — Oferta com áudio

**Objetivo:** quem lê pouco entende a oferta ouvindo. O valor é a primeira informação.

**Conteúdo**

1. Título: "Nova oferta para você".
2. Botão grande com ícone de som: "Ouvir a oferta". Duração: "12 segundos".
3. Valor, o maior texto da tela: "Você recebe R$ 150,00". Etiqueta "Ilustrativo". Apoio: "A diária é inteira sua. A taxa do aplicativo é paga pelo bar."
4. "Função: garçom ou garçonete".
5. "Lugar: Bar da Praça, Taguatinga. A 6 km de você."
6. "Quando: sábado, 12 de dezembro, das 18h às 23h."
7. Bloco "Como é o local", com a origem "Informado pelo bar": "Entrada com degrau" · "Banheiro acessível".
8. Botão: "Ver as regras do turno".
9. Botão secundário: "Recusar".

**Texto do áudio:** "Turno de garçom ou garçonete no Bar da Praça, em Taguatinga. Sábado, doze de dezembro, das dezoito às vinte e três horas. Você recebe cento e cinquenta reais. A entrada tem degrau. O banheiro é acessível."

**Estados**

| Estado | O que aparece | Prioridade |
|---|---|---|
| Parado | Botão "Ouvir a oferta". | P0 |
| Tocando | Botão vira "Pausar", com o tempo correndo. O texto do áudio aparece abaixo. | P0 |
| Acessibilidade não informada | No bloco do local: "O bar não informou a acessibilidade do local." | P1 |
| Vaga preenchida | "Esta vaga já foi preenchida." e o botão "Voltar às ofertas". | P1 |
| Áudio com falha | O texto do áudio aparece no lugar do botão. | P2 |
| Horas da semana | Linha: "Com este turno, você soma 29 horas nesta semana." Sem bloqueio. | P2 |

**Leitor de tela:** a ordem de leitura é valor, função, lugar, quando, local. O botão de áudio não toca sozinho.

---

## W02 — Regras do turno e aceite

**Objetivo:** as regras cabem em três perguntas e existem em três formatos. Recusar aparece com o mesmo respeito de aceitar.

**Conteúdo**

1. Título: "Regras do turno".
2. Seletor de formato, três opções: "Texto simples" · "Áudio" · "Libras".
3. Conteúdo, igual nos três formatos:

| Pergunta | Texto |
|---|---|
| "Quanto você recebe" | "R$ 150,00. A diária é inteira sua." |
| "Como é o local" | "A entrada tem degrau. O banheiro é acessível. Quem informou foi o bar." |
| "Se der errado" | "Se o bar cancelar com menos de 24 horas, você recebe metade da diária. Com menos de 2 horas, recebe a diária inteira." |
| | "Se você não puder ir, avise pelo aplicativo. Não há punição automática." |
| | "Se houver um problema no turno, toque em Ajuda. Uma pessoa analisa o caso." |

4. A etiqueta "Regra em validação" acompanha as frases de cancelamento.
5. Barra fixa no fim da tela:
   - Botão: "Aceitar turno".
   - Botão secundário: "Recusar".
   - Texto: "Recusar não muda nada para você."

**Formatos**

| Formato | O que aparece | Prioridade |
|---|---|---|
| Texto simples | As três perguntas, em blocos. É o formato inicial. | P0 |
| Áudio | Um tocador por pergunta. O texto continua visível. | P0 |
| Libras | Vídeo vertical com intérprete, com o texto ao lado ou abaixo. | P0 |
| Libras sem vídeo gravado | Quadro do vídeo com o rótulo "Posição do vídeo em Libras. Vídeo ainda não gravado." | P0, se não houver vídeo |
| Vídeo com falha | "O vídeo não carregou." O texto simples continua aberto. | P2 |

Não usar avatar animado nem vídeo de outro conteúdo no lugar do intérprete.

---

## W03 — Aceite registrado

**Objetivo:** confirmar o aceite e dizer o que acontece depois.

**Conteúdo**

1. Confirmação: "Você aceitou o turno".
2. Texto: "O bar confirma a pessoa. Você recebe um aviso quando ele responder."
3. Texto: "O bar ainda pode escolher outra pessoa."
4. Resumo: "Bar da Praça · sábado, 12 de dezembro · das 18h às 23h · R$ 150,00".
5. Atalho da demo: "Ver como quem contrata".

**Estados**

| Estado | O que aparece | Prioridade |
|---|---|---|
| Aceite | Como acima. | P0 |
| Recusa | "Recusa registrada." "Nada muda para você. Você continua recebendo ofertas." Botão: "Voltar às ofertas". | P1 |

---

## C05 — Perfil sem marcadores

**Objetivo:** quem contrata decide pela função e pelo histórico. A tela diz o que escondeu e por quê.

**Conteúdo**

1. Título: "Rita aceitou o turno".
2. No lugar da foto: a inicial "R" em uma forma neutra. Texto para leitor de tela: "Sem foto".
3. "Rita". "Garçom ou garçonete".
4. Bloco "Histórico":
   - "23 turnos concluídos"
   - "Chegou no horário em 22 de 23 turnos"
   - "Chamada de novo por 4 estabelecimentos"
5. Bloco "Certificados": "Boas práticas na manipulação de alimentos". Origem: "Informado pela pessoa".
6. Bloco "O que você não vê aqui": "Foto, idade e endereço. A escolha é pela função e pelo histórico."
7. Botão: "Confirmar Rita".
8. Botão secundário: "Ver outra pessoa".

O histórico usa fatos contados. Não há nota em estrelas nem comentário livre.

**Estados**

| Estado | O que aparece | Prioridade |
|---|---|---|
| A confirmar | Como acima. | P0 |
| Confirmada | "Rita confirmada para sábado, às 18h." Atalho da demo: "Ver como quem trabalha". | P0 |
| Outra pessoa | O próximo perfil, no mesmo formato. | P1 |
| Ninguém aceitou | "Ninguém aceitou ainda. 14 pessoas foram avisadas." | P2 |

---

## W04 — Chegada e saída

**Objetivo:** registrar o início e o fim do turno com um toque cada.

**Conteúdo comum**

1. Título: "Seu turno de hoje".
2. "Bar da Praça, Taguatinga · das 18h às 23h".
3. Botão fixo: "Ajuda". Texto: "Uma pessoa atende."

**Estados**

| Estado | O que aparece | Prioridade |
|---|---|---|
| Antes da chegada | Situação: "Você está no local." Botão: "Registrar chegada". | P0 |
| Em andamento | "Chegada registrada às 17:58." Pagamento: "Reservado", com a etiqueta "Fluxo demonstrativo". Botão: "Registrar saída". | P0 |
| Longe do local | "Você está a 900 m do local. Chegue mais perto para registrar. Se o endereço estiver errado, peça ao bar para confirmar a sua chegada." | P1 |
| Ajuda aberta | "Conte o que aconteceu, por texto ou por áudio. Uma pessoa responde a você." | P1 |

Depois de "Registrar saída", abre a W05.

---

## W05 — Pagamento com estados

**Objetivo:** o dinheiro tem um caminho visível, com nome para cada estado.

**Conteúdo**

1. Confirmação: "Saída registrada às 23:02".
2. Linha do tempo vertical, com a etiqueta "Fluxo demonstrativo":

| Passo | Texto | Situação na demo |
|---|---|---|
| "Reservado" | "O bar reservou R$ 165,00 ao publicar a vaga." | Feito |
| "Saída confirmada" | "Você registrou a saída às 23:02." | Feito |
| "Liberado" | "R$ 150,00 liberados para você." | Atual |

3. Bloco "Outros estados":
   - "Em disputa: há uma contestação. Uma pessoa analisa."
   - "Devolvido: o valor voltou para o bar, inteiro ou em parte."
4. Texto: "As condições e os prazos reais dependem do contrato com o provedor de pagamento."
5. Atalho da demo: "Ver no painel".

**Movimento:** ao abrir, "Reservado" e "Saída confirmada" já estão feitos. "Liberado" acende em seguida. Com a opção do sistema de reduzir movimento, a tela abre no estado final.

**Estados**

| Estado | O que aparece | Prioridade |
|---|---|---|
| Liberado | Como acima. | P0 |
| Em disputa | O terceiro passo vira "Em disputa". Texto: "O bar contestou este turno. Uma pessoa analisa e responde a você. Nada muda até a resposta." | P1 |
| Devolvido | O terceiro passo vira "Devolvido". Texto: "O bar cancelou. Você recebe a parte prevista na regra de cancelamento." | P2 |

---

## P01 — Painel por região

**Objetivo:** mostrar o resultado somado por região, sem nome de ninguém, com a regra do recorte mínimo à vista.

**Conteúdo**

1. Cabeçalho: marca ConectaDF e "Painel público". Rótulo "Dados simulados".
2. Frase fixa: "Sem nomes. Recorte com menos de 20 pessoas não aparece."
3. Filtros: "Região: todas" · "Período: últimos 30 dias" · "Função: todas".
4. Três indicadores, cada um com a taxa e a conta:

| Indicador | Taxa | Conta |
|---|---|---|
| "Vagas com acessibilidade informada" | "65%" | "78 de 120 vagas publicadas" |
| "Candidaturas concluídas" | "75%" | "264 de 352 candidaturas iniciadas" |
| "Saídas confirmadas" | "95%" | "160 de 168 chegadas registradas" |

5. Tabela por região:

| "Região" | "Pessoas que trabalharam" | "Turnos concluídos" | "Vagas com acessibilidade informada" |
|---|---|---|---|
| Plano Piloto | 44 | 55 | 21 de 30 |
| Taguatinga | 31 | 42 | 18 de 24 |
| Ceilândia | 28 | 37 | 22 de 36 |
| Samambaia | 22 | 26 | 17 de 30 |
| Park Way | "Menos de 20 pessoas. Não exibido." | | |

6. Nota da tabela: "Os totais somam só as regiões exibidas."
7. Bloco "Contexto público", separado do resto: "Estes dois números são públicos e reais."
   - "178 mil pessoas trabalham no setor privado sem carteira no DF." Fonte: "IBGE, PNAD Contínua, 3º trimestre de 2026."
   - "72 mil pessoas trabalham em alojamento e alimentação no DF." Fonte: "IBGE, PNAD Contínua, 4º trimestre de 2025."

**Chegada do turno da demo:** ao abrir pela W05, a linha de Taguatinga passa de 41 para 42 turnos e ganha o aviso "1 turno somado agora". Os indicadores já contam a vaga, a candidatura e a saída da demo.

**Estados**

| Estado | O que aparece | Prioridade |
|---|---|---|
| Geral | Como acima. | P0 |
| Linha escondida | A linha do Park Way, sem números, com o motivo escrito. | P0 |
| Filtro sem recorte exibível | "Nenhum recorte com 20 pessoas ou mais neste filtro." | P1 |

**Fora da tela:** logo ou nome de órgão público, nome de pessoa, nome de estabelecimento, mapa com ponto por endereço.

---

## Peças que se repetem

O design system do projeto define o visual de cada uma.

| Peça | Onde aparece |
|---|---|
| Faixa da demo | Todas |
| Etiqueta de origem: "Ilustrativo", "Fluxo demonstrativo", "Regra em validação", "Informado pelo bar", "Análise feita por modelo de linguagem" | C01, C03, C04, W01, W02, W04, W05 |
| Botão principal e botão secundário | Todas |
| Trecho sinalizado e cartão de correção | C01 |
| Opção de escolha com ícone de marcado | C02 |
| Cartão da conta | C03, W01 |
| Tocador de áudio | W01, W02 |
| Seletor de formato | W02 |
| Quadro de vídeo em Libras | W02 |
| Inicial no lugar da foto | C05 |
| Lista de fatos do histórico | C05 |
| Linha do tempo de pagamento e etiqueta de estado | C04, W04, W05 |
| Indicador com taxa e conta | P01 |
| Linha de tabela escondida | P01 |
