# Stick Figure Studio: mecânica, cenário e figurino
**Fábrica de Histórias · 05/12/2026 · registro técnico dos testes de Gepetto**

**Resultado:** o Stick Figure Studio é um candidato para a mecânica 2D da Fábrica. Renderizei duas bancadas com o motor público, sem alterar a Fábrica nem substituir os experimentos anteriores. A aparência dos bonecos de teste não é uma decisão editorial. Não existe um personagem de produção a preservar: primeiro validamos ações e continuidade; depois vestimos o elenco de cada história.

- [Código testado, revisão 448879a](https://github.com/mariobilly/stick-figure-studio/tree/448879a)
- [API de direção usada como referência](https://github.com/mariobilly/stick-figure-studio/blob/448879a/mcp/API.md)
- [Clipes, personagens e cadastro de peças](https://github.com/mariobilly/stick-figure-studio/blob/448879a/js/library.js) · [Ações](https://github.com/mariobilly/stick-figure-studio/blob/448879a/js/actions.js) · [Esqueleto](https://github.com/mariobilly/stick-figure-studio/blob/448879a/js/rig.js)
- [Checkpoint anterior do LABS](2026-12-04_checkpoint_labs.md). Stick Figure Studio não é o Stick Motion estudado ali, nem o PySpine em Python. O PySpine foi consultado, mas não foi usado para produzir estes vídeos.

**Continuação da bancada:** [Revideo 2.5D + Stick Figure Studio, prova do Evan V2 aprovada](2026-12-05_revideo_cenarios_2_5d_integracao_evan.md). O registro inclui arquitetura de camadas, correção do recorte da cabeça e contrato inicial da skill de design.

## 1. Evidências e catálogo

| Evidência | Arquivo entregue no chat de Gepetto | O que demonstra |
| --- | --- | --- |
| Prova A | `Fabrica-Prova-de-Mecanica.mp4` · 6,25 s · 150 quadros · 24 fps | Dois personagens prontos do Studio, palito e cartoon, receberam as mesmas ações: andar até um ponto, parar, pular, virar e voltar. A posição final foi checada. A virada lateral é um espelhamento, não uma meia-volta articulada. |
| Prova B | `Fabrica-Bancada-26-Movimentos.mp4` · 64,25 s · 1.542 quadros · 24 fps · sem áudio | 26 ações em 20 planos: 15 exemplos feitos com recursos nativos e 11 compostos na bancada. Vários planos encadeiam ações; **não** é uma cena contínua de 64 s nem um episódio completo. |
| Reprodução | `Fabrica-Catalogo-e-Testes.zip` · `CATALOGO.md`, `bancada.cjs`, `resultado.json`, `package.json` | Receita da Prova B, capítulos, medições e testes de estresse. O ZIP foi entregue junto do segundo vídeo; os arquivos binários não estão incorporados neste Markdown. |

**Prova B, por tempo:** 0:00 andar; 0:03 acenar; 0:05 afirmar com a cabeça; 0:07 encolher os ombros; 0:10 susto; 0:12 pular; 0:15 reverência; 0:17 dança; 0:20 risada; 0:22 negar com a cabeça; 0:24 pensar; 0:27 comemorar; 0:29 piscar; 0:32 correr e virar/voltar; 0:36 agachar e levantar; 0:39 sentar e levantar do banco; 0:43 esconder-se atrás do caixote; 0:47 empurrar caixa; 0:52 abrir, passar e fechar a porta; 0:58 abrir armário alto e simular a troca de lâmpada. Correr e virar vêm de ações da API, não de clipes à parte.

Os 26 itens demonstrados não substituem o inventário anterior da Fábrica. Antes de chamar o conjunto de pronto, mapear cada mecânica exigida para um comando nativo, uma receita reutilizável ou uma lacuna, e validar as sequências de produção completas.

## 2. Como fiz os vídeos

1. Fixei a revisão do Studio. Usei Node.js com Canvas para executar os módulos originais de modelo, rig, biblioteca, ações e render fora da interface. O script forneceu as funções de desenho que o navegador normalmente fornece; a prova foi visual, sem áudio. **Não alterei o motor.**
2. Criei projeto e cenas, defini chão, câmera, ordem de camadas e props. Instanciei os personagens prontos via `addCharacter`. Na Prova A, reutilizei o cenário de rua do Studio; na B, fiz um palco simples e objetos geométricos para isolar cada ação.
3. Chamei as ações de alto nível. `walkTo` recebe personagem, destino horizontal, quadro de início e ritmo; termina em repouso. `gesture` aplica um clipe pelo nome. As duas devolvem um quadro para encadear. **`face` não devolve quadro:** ele muda a orientação no quadro informado. Não usar seu retorno como cursor.
4. Para criar poses novas, converti ângulos das partes do corpo com `rig.relFromWorld` e registrei poses nos quadros de início, ação, espera e retorno com `actions.K`. Para gestos sem contato específico, o Studio permite salvar um intervalo como clipe pela interface ou criar via `clipFromPoses`, cadastrar em `project.clips` e chamar pelo nome. Para um catálogo comum a vários projetos, o Studio tem registro em `Studio.custom`; isso é extensão, não troca de motor.
5. Em ações com objeto, animei também o objeto, e usei `reach` para dirigir o braço ao alvo da cena. No agachamento, prendi os pés no chão e fiz a descida do quadril acompanhar o comprimento das pernas. Não gravei coordenadas de uma maçaneta ou de um chão específico como se fossem universais.
6. Renderizei a linha do tempo em quadros a 24 fps e codifiquei para MP4 com FFmpeg. Conferi quadros representativos, posições e contatos amostrados. O teste não equivale à aprovação visual do episódio nem à homologação de qualquer combinação de personagem, objeto e enquadramento.

Exemplo reduzido da Prova A, para executar no contexto do Studio, com `ch` já criado e começando à esquerda do alvo:

```js
const A = Studio.actions;
let t = A.walkTo(ch, 800, 0);
t = A.gesture(ch, 'Jump', t + 8);
t += 8;
A.face(ch, -1, t);
t = A.walkTo(ch, 350, t + 8);
```

Reprodução da Prova B: extraia o ZIP em pasta isolada; dentro dela, clone o Studio e faça checkout de `448879a`; instale as dependências do `package.json` do pacote com `npm install` e deixe FFmpeg no PATH. `node bancada.cjs saida check` imprime o catálogo e medições; `node bancada.cjs saida stress` repete os casos extremos; `node bancada.cjs saida` renderiza. Não depende de difusão de vídeo.

## 3. Como ligar a mecânica ao cenário

A biblioteca guarda **a intenção e as fases** da ação. A cena fornece **os lugares e objetos**. O agente pede, por exemplo, “abrir só um pouco, espiar e voltar”. A cena indica onde está o chão, a maçaneta ou zona de alcance, o vão, o lado de entrada, o limite de abertura e o ponto onde o rosto fica visível. O compositor resolve a posição do personagem e o tempo do objeto. Não cabe ao roteirista mandar os ângulos de cada junta.

| Cena | O que precisa vir do cenário | Como foi demonstrado / como generalizar |
| --- | --- | --- |
| Agachar e levantar | Chão e apoios dos pés | Capturar os apoios na posição de entrada, descer o quadril proporcionalmente e soltar as travas na transição. O salvamento de clipe pela interface não leva as travas de pé; recalculá-las por cena/personagem. |
| Sentar e levantar | Altura e borda do assento, espaço para joelhos, chão | Ajustei a pose ao banco de teste. Um banco diferente deve expor um ponto de assento; escolher a pose e revisar apoio e enquadramento, não reutilizar o mesmo Y absoluto. |
| Esconder | Frente e bordas do obstáculo, camada de cobertura, ponto de parada | Fiz caminhada, agachamento e caixa desenhada na frente. Para espiar, alterar só a parte do corpo que cruza a borda, sem trazer o boneco inteiro à frente por engano. |
| Empurrar | Face de contato do objeto, trajeto e destino | Sincronizei o deslocamento da caixa com a posição do corpo e dirigi o braço à borda. Isso é encenação controlada, não simulação de massa ou atrito. |
| Porta | Vão, lado, região da maçaneta, ponto de passagem e abertura | Na bancada, simulei abertura em perfil alterando largura aparente da folha, com alcance ligado à maçaneta. Para espiar, usar abertura parcial e rosto no vão; para sair, marcar passagem e sincronizar com a folha. A prova não simulou dobradiça física. |
| Armário alto e lâmpada | Puxador, soquete, altura alcançável e camadas do objeto | Usei alcance acima da cabeça, uma folha animada e troca visual da lâmpada. Não há dedos animados nem procedimento real de troca. Uma silhueta e a mudança de luz já podem contar a ação. |

**Régua visual do Saimon:** num plano narrado curto, a mão ou o braço pode só apontar para a maçaneta ou chegar perto dela. A porta precisa reagir no momento certo. A mão perdida no meio da porta, a folha abrindo sem causa aparente ou o corpo atravessando uma porta fechada quebram a cena. Mostrar dedos apertando, girar a maçaneta no pixel ou simular dobradiça não são exigências. Luz, sombra, ângulo, corte e som podem sugerir contato, desde que não escondam uma contradição. Em close, quando a ação é uma pista ou a tensão depende dela, vale dar mais precisão. Em velocidade normal, se o público entende a ação e continua dentro da história, o plano cumpriu o papel.

## 4. Como vestir o personagem sem refazer os movimentos

- **O que testei:** dois perfis nativos com aparências e escalas diferentes. As mesmas ações puderam ser pedidas com os mesmos nomes. O Studio aceita, entre outros, ajustes de cores, cabelo, formato da cabeça, mangas, altura e largura pelo cadastro do personagem. Isso muda a aparência; não cria outra caminhada.
- **O que eu escolheria para a Fábrica:** manter articulações e proporções compatíveis dentro de cada família de movimento e variar o que aparece: cabeça, corpo, roupa, cores e expressão. Criar um cadastro de personagens por episódio. Usar a aparência mais simples que conte bem a história, inclusive pixel art se isso funcionar melhor.
- **Como vestir com arte própria, confirmado no código da revisão 448879a e exercitado por script na Prova C:** em **Design → Artwork for parts → Use an image**, escolha a parte e importe seu PNG transparente. Ajuste escala, deslocamento X/Y e rotação até o pivô encaixar. Exporte cabeça e tronco na vertical, membros pendendo e sapatos apontando para a direita; para um membro, deixe a junta no centro superior da imagem. **Reuse → Export file** empacota a arte junto com o personagem. [Controles](https://github.com/mariobilly/stick-figure-studio/blob/448879a/js/panels.js#L587-L631).
- **Limite da revisão testada:** os PNGs por parte entram no desenho ilustrado de **perfil/¾**. A vista **frontal ilustrada** segue um caminho vetorial separado; o modo **stick** também não usa esses PNGs. Substituir a cabeça por imagem no perfil pode substituir o rosto procedural; para manter as expressões sem montar outra biblioteca facial, use primeiro PNG no tronco e nas mangas e mantenha a cabeça vetorial. [Render de perfil e seleção de sprites](https://github.com/mariobilly/stick-figure-studio/blob/448879a/js/draw-character.js#L460-L498) · [Render frontal](https://github.com/mariobilly/stick-figure-studio/blob/448879a/js/draw-front.js#L275-L315).
- **Prova C, executada:** `Fabrica-Prova-Figurino-Evan.mp4`, entregue no chat, 7,00 s / 168 quadros a 24 fps. Recortei tronco, mangas e antebraços da jaqueta do Evan no arquivo existente `elenco.png` (The Street Between Stops, EP01), removendo o fundo só nos recortes. Apliquei as peças em `spine`, `upperArmL/R` e `lowerArmL/R`. O lado A usa o vetor padrão; o B usa os PNGs, com o mesmo esqueleto, cenário e linha do tempo. Aproximação, abertura parcial e olhar pelo vão; cabeça procedural mantida. As chaves permaneceram idênticas. Quatro amostras em perfil confirmaram a diferença visual; o quadro frontal de controle teve zero pixels diferentes na área renderizada dos dois lados, sem contar as legendas. Portanto, o PNG vestiu o esqueleto em ¾; a volta ao vetor de frente é uma limitação observada, não uma hipótese. A prova não importou o Evan de corpo inteiro nem mudou o motor.
- Mudar só roupa e cor tende a preservar o movimento. Mudar proporções de braço/perna, pivô ou número de articulações exige recalibrar alcance e chão. O primeiro ensaio demonstrou isso: a mesma descida fixa de 75 px produziu desvios de aproximadamente 15 px em sentidos opostos entre dois bonecos.

## 5. Validação e limites

- Na bancada ampliada, o agachamento manteve o ponto de apoio nas amostras de dois bonecos. No ensaio adicional profundo, a trava manteve as âncoras em cinco escalas (0,65; 0,90; 1,15; 1,35; 1,65). É uma medição de coordenadas, não nota de atuação.
- Depois da calibração, mão e alvo coincidiram dentro da resolução reportada (0,1 px) nos trechos amostrados de caixa, porta e armário. Antes de calibrar, as mesmas ações tinham erros grandes, de até aproximadamente 189 px ao fechar a porta. **Esses números diagnosticam a bancada. Não são meta visual para cada plano.**
- O motor não acusa todo pedido inválido: andar 25 px ficou parado; um alvo impossível ficou a 364,6 px da mão sem erro; um clipe inexistente devolveu o quadro inicial. A preparação deve rejeitar ação não cadastrada, retorno sem avanço quando deveria haver movimento, destino não atingido, alvo fora de alcance e amostragem vazia em verificações obrigatórias. Em seguida, assistir ao plano inteiro sem pausar para validar leitura, ritmo e continuidade.
- Não validei caminhada com todos os enquadramentos, troca genérica de qualquer figurino ou importação de PNG de corpo inteiro, compatibilidade automática com todo móvel/porta nem o rendimento num episódio de 9–12 minutos. A ferramenta mostrou que é possível dirigir sequências **sem inventar outro motor**. A entrega completa ainda depende de transformar as ações de contato em receitas por cenário e verificar o catálogo necessário.
