# ConectaDF: fluxo da demonstração

**Redação: 05/12/2026.** Este arquivo define o percurso que a banca vê nos 105 segundos de demonstração do roteiro do pitch. A especificação de cada tela está em [telas-demo.md](telas-demo.md). A identidade visual segue o design system do projeto.

Só entra aqui o que aparece na tela ou responde a uma pergunta provável da banca.

## 1. Nome

- **ConectaDF** é o nome provisório do produto demonstrado.
- **Frila** é o aplicativo que já existia. O pitch cita o Frila uma vez, por causa da regra de originalidade. As telas da demo levam a marca ConectaDF.
- A cooperativa do horizonte deixa de ter nome próprio nas telas. **[PROPOSTA]** Chamar de "a cooperativa".

## 2. O que a demo precisa provar

Quem vive de turno avulso sai de casa com três perguntas. Cada uma vira uma resposta visível na tela.

| Pergunta do pitch | Resposta na tela | Tela |
|---|---|---|
| Quanto vou receber? | O valor aparece antes do aceite. A diária vai inteira para quem trabalha. | C03, W01 |
| O lugar me recebe? | O texto da vaga é verificado. O bar informa como é o local. O perfil não mostra foto, idade nem endereço. | C01, C02, C05 |
| O que acontece se der errado? | A regra de cancelamento aparece antes de contratar. Recusar não muda nada. O pagamento tem estados visíveis. | C03, W02, W05 |

## 3. Pessoas e dados da demo

Todas as pessoas, os lugares e os números abaixo são fictícios. As telas mostram o rótulo "Dados simulados" o tempo todo.

| Item | Valor na demo |
|---|---|
| Quem contrata | Célia, dona do Bar da Praça, em Taguatinga |
| Quem trabalha | Rita, atendimento de salão, mora em Ceilândia, lê pouco |
| Turno | Sábado, 12 de dezembro, das 18h às 23h |
| Diária | R$ 150,00 (ilustrativo), inteira para Rita |
| Taxa do aplicativo | R$ 15,00 (ilustrativo), paga pelo bar |
| Total para o bar | R$ 165,00 (ilustrativo) |
| Distância | 6 km, dentro do raio de aviso do Frila |
| Acessibilidade informada | Degrau na entrada. Banheiro acessível. |
| Modo de contratação | Seleção: o bar confirma a pessoa |

Duas pessoas servem para testar variações, fora do percurso principal:

- **Jéssica**, surda, usa Libras. Testa a aba de Libras e os avisos por texto.
- **Davi**, baixa visão, usa leitor de tela. Testa ordem de leitura, contraste e texto ampliado.

## 4. Percurso principal

Doze telas, cerca de dezesseis toques. Os códigos são os de [telas-demo.md](telas-demo.md): `C` é quem contrata, `W` é quem trabalha, `P` é o painel, `T` é a moldura da demo.

```mermaid
flowchart TD
    T00[T00 Entrada da demo] --> C01
    subgraph Contrata[Quem contrata]
        C01[C01 Nova vaga: texto verificado] --> C02[C02 Como é o local]
        C02 --> C03[C03 Valor aberto e cancelamento]
        C03 --> C04[C04 Vaga publicada]
        C05[C05 Perfil sem marcadores]
    end
    subgraph Trabalha[Quem trabalha]
        W01[W01 Oferta com áudio] --> W02[W02 Regras do turno e aceite]
        W02 --> W03[W03 Aceite registrado]
        W04[W04 Chegada e saída] --> W05[W05 Pagamento com estados]
    end
    C04 -->|troca de papel| W01
    W03 -->|troca de papel| C05
    C05 -->|troca de papel| W04
    W05 --> P01[P01 Painel por região]
```

| Tempo | Fala do roteiro | Tela e toques |
|---|---|---|
| 1:00 | "Os dados desta demonstração são simulados." | **T00.** Tocar em "Sou quem contrata". |
| 1:05 | "Sou dona de um bar e escrevo a vaga: garçom com boa aparência. Um modelo de linguagem lê o texto e sinaliza o trecho." | **C01.** Tocar em "Verificar texto". O trecho fica marcado. |
| 1:15 | "Eu corrijo..." | **C01.** Tocar em "Usar sugestão". Tocar em "Continuar". |
| 1:20 | "...e informo como é o local: tem degrau na entrada e banheiro acessível." | **C02.** Marcar as duas opções. Tocar em "Continuar". |
| 1:28 | "Antes de publicar, vejo a conta aberta. A diária vai inteira para quem trabalha. A taxa do aplicativo é minha, em linha separada. E a regra de cancelamento aparece antes de eu contratar." | **C03.** Sem toque durante a fala. Tocar em "Publicar vaga". |
| 1:42 | (sem fala) | **C04.** Tocar em "Ver como quem trabalha". |
| 1:45 | "Agora sou quem trabalha. Leio pouco, então ouço a oferta: valor, lugar e horário." | **W01.** Tocar em "Ouvir a oferta" por dois segundos. Tocar em "Ver as regras do turno". |
| 1:55 | "As regras do turno estão em áudio, em texto simples e em Libras. Aceito. Se eu recusasse, nada mudaria para mim." | **W02.** Tocar na aba "Libras". Tocar em "Aceitar turno". |
| 2:08 | (sem fala) | **W03.** Tocar em "Ver como quem contrata". |
| 2:10 | "O bar confirma vendo meu primeiro nome, minha função e meu histórico. Sem foto, sem idade, sem endereço." | **C05.** Tocar em "Confirmar Rita". Tocar em "Ver como quem trabalha". |
| 2:20 | "Registro a chegada e a saída." | **W04.** Tocar em "Registrar chegada". Tocar em "Registrar saída". |
| 2:27 | "O pagamento passa de reservado a liberado. Este trecho é demonstrativo: as condições reais dependem do contrato com o provedor de pagamento." | **W05.** A linha do tempo avança sozinha. Tocar em "Ver no painel". |
| 2:37 | "Por fim, o turno entra no painel por região, sem o nome de ninguém. Recorte com menos de vinte pessoas não aparece." | **P01.** Taguatinga passa de 41 para 42 turnos. A linha do Park Way aparece escondida. |

Os tempos são estimativa. Ninguém cronometrou.

## 5. Moldura da demo

Três elementos existem só para a apresentação. Eles não fazem parte do produto e têm visual próprio, para a banca não confundir.

1. **Rótulo "Dados simulados".** Fixo no topo de todas as telas.
2. **Indicador de papel.** Ao lado do rótulo: "Vendo como quem contrata" ou "Vendo como quem trabalha". Texto e ícone, nunca só cor.
3. **Atalho de troca de papel.** Botão no fim das telas C04, W03 e C05. No produto real, a outra pessoa receberia um aviso no próprio aparelho.

A demo roda em um aparelho só. As telas de quem contrata e de quem trabalha são de celular. O painel é uma página larga, para projetor. **[PROPOSTA]** A equipe confirma se o lado de quem contrata no Frila publicado é aplicativo ou web.

## 6. Desvios que viram tela

Cada desvio tem prioridade:

- **P0:** está no percurso principal.
- **P1:** tela ou estado pronto para abrir se a banca perguntar.
- **P2:** só documentado. Não tem tela na demo.

### Fluxo 1: quem contrata publica a vaga (C01 a C04)

| Se acontecer | A tela faz | Prioridade |
|---|---|---|
| O texto tem trecho como "boa aparência" | Marca o trecho, explica o motivo e oferece uma sugestão. Não publica enquanto o trecho estiver lá. | P0 |
| O texto tem mais de um trecho ("só homem", "até 30 anos") | Marca cada um, com um motivo por trecho. | P1 |
| O texto não tem problema | Mostra "Nada a corrigir" e libera o próximo passo. | P1 |
| O modelo fica em dúvida | Não marca nem aprova. Avisa que uma pessoa revisa antes de publicar. | P1 |
| O modelo não responde | Avisa que a análise não rodou e manda o texto para revisão de uma pessoa. | P1 |
| O requisito é legítimo ("experiência com bandeja") | Não marca. | P2 |
| Quem contrata discorda da marcação | Botão "Pedir revisão de uma pessoa". A vaga fica em rascunho. | P1 |
| Quem contrata não sabe como é o local | Opção "Não sei informar". A vaga sai com "Acessibilidade não informada". | P1 |
| Quem contrata deixa o campo em branco | Vale o mesmo que "Não sei informar". O campo não é obrigatório. | P2 |
| O valor fica vazio ou zero | O botão "Publicar vaga" fica desligado, com o motivo escrito. | P2 |

O aplicativo não impõe piso nem bloqueia valor. Isso é decisão da cooperativa, no horizonte.

### Fluxo 2: quem trabalha ouve e aceita (W01 a W03)

| Se acontecer | A tela faz | Prioridade |
|---|---|---|
| A pessoa lê pouco | Botão grande "Ouvir a oferta". O áudio fala valor, lugar e horário. | P0 |
| A pessoa é surda | As regras têm aba em Libras. Todo áudio tem o mesmo conteúdo em texto. | P0 |
| A pessoa recusa | Mostra "Recusa registrada. Nada muda para você." e volta às ofertas. | P1 |
| A vaga já foi preenchida | Mostra "Esta vaga já foi preenchida" e volta às ofertas. | P1 |
| O bar não informou a acessibilidade | Mostra "Acessibilidade não informada pelo bar". | P1 |
| O áudio não toca | Mostra o texto do áudio no lugar. | P2 |
| O vídeo em Libras não carrega | Avisa e mantém o texto simples aberto. | P2 |
| A pessoa usa leitor de tela ou texto ampliado | Toda tela funciona nesses modos. | P1 |
| O turno aumenta muito as horas da semana | Mostra a soma das horas. Não bloqueia. | P2 |

### Fluxo 3: confirmação, turno e pagamento (C05, W04, W05)

| Se acontecer | A tela faz | Prioridade |
|---|---|---|
| Quem contrata pergunta pela foto | Bloco "O que você não vê aqui" explica o motivo. | P0 |
| Quem contrata não quer essa pessoa | Botão "Ver outra pessoa". Nada muda para quem não foi escolhido. | P1 |
| Ninguém se candidatou ainda | Mostra "Ninguém aceitou ainda" e quantas pessoas foram avisadas. | P2 |
| A pessoa está longe do local na chegada | Mostra a distância e pede a confirmação de quem contrata. | P1 |
| O aparelho está sem internet | Registro guardado no aparelho. Entra no piloto, não na demo. | P2 |
| Quem contrata contesta o turno | O pagamento vai para "Em disputa". Uma pessoa analisa. | P1 |
| Quem contrata cancela | Vale a regra mostrada em C03. O pagamento vai para "Devolvido", inteiro ou em parte. | P2 |
| Algo dá errado durante o turno | Botão "Ajuda" fixo em W04. Uma pessoa atende. | P1 |

### Fluxo 4: painel por região (P01)

| Se acontecer | A tela faz | Prioridade |
|---|---|---|
| Um turno é concluído | A região soma o turno, sem nome. | P0 |
| O recorte tem menos de 20 pessoas | A linha aparece, sem números, com o motivo. | P0 |
| O filtro deixa tudo abaixo de 20 pessoas | Mostra "Nenhum recorte com 20 pessoas ou mais neste filtro". | P1 |
| Alguém pede dado de uma pessoa | Não existe essa tela. Só a própria pessoa compartilha o seu extrato, no horizonte. | P2 |

Os totais do painel somam apenas as regiões exibidas. Se somassem tudo, daria para descobrir o número escondido por subtração.

## 7. O que as telas não dizem

Vale para todo texto de tela. É a mesma lista do roteiro.

- "Garantido", "na hora" ou "sem calote" sobre pagamento.
- "Inédito", "único" ou "primeiro".
- Nome ou logo de órgão público. Não há integração nem parceria.
- "Plenamente acessível". As telas dizem o que existe: áudio, texto simples e Libras.
- Que o ConectaDF vistoriou o local. A acessibilidade é informada por quem contrata.
- Número sem fonte e período.

## 8. A confirmar pela equipe

1. A grafia do nome.
2. Os quatro pontos do roteiro: modelo ao vivo, diária inteira, recusa sem consequência e perfil sem foto no app publicado.
3. Se há vídeo em Libras gravado por intérprete. Sem ele, a aba mostra só a posição do vídeo, com rótulo.
4. Os valores da regra de cancelamento. Estão marcados "em validação".
5. Quais telas P1 serão construídas.
