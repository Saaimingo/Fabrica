<!-- Transcrição textual histórica do Google Docs por ChatGPT em 2026-12-03. Título original: MEMORIA_PROJETO V3.md. Fonte: https://docs.google.com/document/d/1TV8MK3FaegOXR53mQSEuB7U4DhBwC-alf35e-IZ-X6o/edit . Revisão: AHj4eMTc-Soujga_Xs9btLkFop2yR9Yky0No9nct3d9ZgiRHMjkpadZvEoWSIaH7YtjeeMS68cvyw3ujOSrJHrvYUl-XdJCDppgVm74tcSA. Preserva o texto retornado; formatação nativa, links internos e elementos não textuais podem não ser reproduzidos. Não é especificação vigente nem validação das afirmações históricas. -->

# Memória Viva do Projeto — Fábrica de Canais & Conteúdo Animado

Instrução para futuros agentes/sessões: Leia este arquivo antes de continuar qualquer tarefa. Sempre que uma etapa for concluída ou uma decisão arquitetural mudar, atualize este arquivo para manter o histórico contínuo.

## 1. Status Atual (28/11/2026)

- Visão de Negócio Consolidada (Fábrica Multi-Nicho Recorrente & Linha de Montagem em Estoque): O projeto opera como uma fábrica escalável de canais automatizados (meta financeira: escada US$ 500 → US$ 1.000 → US$ 2.000+/mês no mercado de língua inglesa/europeu via YPP), operando cada canal como um ativo financeiro com ciclo de vida definido (incubação, escala e encerramento frio/kill switch em caso de declínio). O modelo de produção foi estruturado em lotes semanais de 4 episódios (Segunda: roteiros e manifestos; Terça: geração de âncoras e sequências; Quarta: render em lote 1-clique; Quinta: auditoria e agendamento), acumulando estoque ("gordura") de até 30 dias adiantados para escalar múltiplos canais sem gargalos.

- Motor Visual Local (C:\Fabrica\estudio\StickmanEngine\):

- Engine: Godot 4 renderizando deterministicamente a 24 fps em 1920x1080 via FFmpeg (h264, yuv420p).

- OS-2.01 / Guinada Arquitetural Consolidada (Sprite Sheets / Frame-Swap): Confirmada a migração definitiva da animação procedural complexa por esqueleto/IK para a arquitetura leve baseada em Sprite Sheets / Frame-Swap (4x2 células de 512x512, folhas 2048x1024 RGBA), corte seco snappy, sincronia de voz com Kokoro TTS e cenários em camadas.

- OS-2.02 (Elenco Base, Fatiador & Auditoria Visual — CONCLUÍDA E APROVADA EM 28/11/2026):

- Elenco Oficial Validado: assets/elenco/mr_hollow_base.png (apresentador de terno escuro + chapéu fedora e rosto vazio) e assets/elenco/caleb_atendente.png (atendente de moletom/jaqueta e boné), ambos em 2048x1024 RGBA, 8 poses cada, sola alinhada em y = 475 (878–880 px no palco 1920x1080).

- Fatiador Determinístico (tools/gerar_elenco_sheet.py): Testado e blindado contra 9 defeitos reais descobertos nas rodadas de inspeção:

- Detecção automática de cor de fundo (#E1E1E1 real vs. #E6E6E6) e ajuste do limiar de inundação (flood fill de 22 para 8) para evitar talho de 40 px no meio do terno cinza.

- Detector de coluna de grade ajustado para exigir 97% de cobertura, eliminando listra vertical transparente da cabeça ao sapato.

- Divisão dinâmica das linhas da grade pelo vão vazio real em vez da metade geométrica, impedindo que pés da linha superior invadissem cabeças da linha inferior.

- Sementes de borda + limpeza de fileira isolada, eliminando a barra clara residual da linha de chão (cinza 151) e sombra sob os sapatos.

- Recorte justo pelo conteúdo real antes da montagem, garantindo sola cravada em y = 475 (antes variava entre 461–474).

- Reconstrução de cor nas bordas semitransparentes (C = (P − fundo·(1−a)) / a), removendo o contorno branco de 1–2 px de anti-aliasing sobre palco escuro.

- Extração de halo/brilho de luzes (_mascara_brilho, _esmaecer_borda, _caixa_brilho): corrigida a reprovação da primeira auditoria (teste_os202.mp4), onde o feixe da lanterna do Caleb (Pose 5) e o halo do lampião do Mr. Hollow (Pose 6) formavam blocos brancos opacos. Implementada rampa de alfa própria (GANHO_BRILHO = 2.0), esmaecimento de 24 px nas bordas da célula, bloqueio de invasão na camisa branca pelo contorno preto e preservação do vidro creme do lampião como fonte de luz.

- Física de salto no palco (teste_elenco_os202.gd + assets/cenario/sombra_piso.png): corrigida a reprovação da Pose 4 do Caleb (susto no ar congelado sem apoio), mantendo contrato único de sola y = 475 na folha e aplicando arco parabólico de 92 px em 30 quadros no Godot acompanhado de sombra dinâmica no piso em y = 880.

- Aprovação Final (@auditor-youtube em teste_os202_2.mp4): Aprovado para fechamento de bancada com Nota Técnica dos Assets: 9.0 / 10 (Anatomia/Continuidade: 9.5; Atuação/Poses: 8.5; Câmera/Física de Salto: 8.0).

- Skills Ativas na Conta Gemini:

- radar-nichos: Matriz comparativa de 5 pilares + protocolo de ciclo de vida e kill switch.

- auditor-youtube: Auditoria multimodal de vídeos renderizados contra régua comercial (nota de corte 8.5).

- showrunner-brasil e fábrica-de-história-roteirista-showrunner-canal-brasil: Pesquisa documental anti-apostila e estruturação de roteiros em episodio.json.

## 2. Decisões Arquiteturais e de Negócio Travadas

- Arquitetura Catalogada e Determinística ("Fábrica 1-Clique" Sem Mão Agêntica no Render):

- Cada episódio é empacotado em diretório próprio indexado numericamente (episodios/<id_episodio>/) com subpastas rígidas:

- 01_cenarios/ (001.png, 002.png...)

- 02_mocinhos/ (001.png, 002.png...)

- 03_viloes/ (001.png, 002.png...)

- 04_extras/ (objetos, efeitos, overlays)

- 05_audio/ (fala_001.wav gerados pelo Kokoro + SFX)

- manifesto/ (separação em 3 camadas do mesmo enredo)

- Tríade de Manifestos por Episódio:

- 01_historia_mestra.md: Enredo completo com contexto, clima e intenção visual.

- 02_narracao_kokoro.txt: Texto corrido oral limpo e foneticamente ajustado para o Kokoro TTS.

- 03_timeline_fabrica.json: Linhas sequenciais determinísticas apontando diretamente os índices das pastas (cenario: "001", mocinho: "001", vilao: "001", audio: "fala_001.wav", câmera e poses) para um Palco Universal no Godot executar sem intervenção manual.

- Protocolo de Continuidade Visual na Geração de Sequências (Dupla Referência + DNA Imutável):

- Validadas sequências visuais contínuas da minissérie piloto The Last Shift at Mile 47 (evolução progressiva de cenários: beco com porta iluminada e dossiê, conveniência com recibo voando e vulto na porta/monitor, bombas na chuva com pegadas, sala de câmeras com vulto; e sequência quadro a quadro do Mr. Hollow espreitando e saindo pela porta).

- Regra operacional para o agente gerador de imagens: partir de PNGs-âncora limpos (Nano Banana) e gerar sequências de até 10 quadros enviando sempre Dupla Referência (Imagem 1: Âncora Mestra 001.png + Imagem 2: Quadro Anterior N-1), cabeçalho fixo de DNA visual, micro-passos de 15–25% por quadro e reset de âncora a cada 4–5 quadros (ou mudança de ângulo).

- Para artes vindas de ferramentas com marca d'água fixa no canto inferior direito (ex.: Dola AI), incluir rotina automática de higienização de canto/reenquadramento 1920x1080 no ingestor antes do render.

- Modelo de Fábrica & Ciclo de Vida de Ativos (@radar-nichos): Validação prévia do nicho (corte >= 7.5 na matriz), validação de retenção/CTR na incubação (meses 1–2), escala do vencedor e acionamento de kill switch após 60–90 dias de queda sem recuperação.

- Alinhamento às Regras de Monetização YouTube (Nov/2026 e Fev/2027): Personagens autorais consistentes e narrativa original (100% conformes à política contra inauthentic content / AI slop), mirando monetização do canal em inglês antes de 01/02/2027 (quando o requisito sobe de 4.000 para 8.000 horas assistidas).

- Execução Agêntica em Blocos e Auditoria Visual: Ordens de serviço executadas em blocos sequenciais com checkpoints headless e auditoria visual multi-frame via @auditor-youtube antes de considerar qualquer etapa concluída.

## 3. Próximos Passos Imediatos

- Executar a OS-2.03 (Higienizador de Cenários + Palco Universal Catalogado + Piloto The Last Shift at Mile 47):

- Implementar rotina automática de limpeza de marca d'água no canto inferior direito e padronização 1920x1080 dos cenários.

- Criar a estrutura de pastas catalogadas (01_cenarios/, 02_mocinhos/, 03_viloes/, 05_audio/, manifesto/) e o palco universal no Godot lendo 03_timeline_fabrica.json.

- Integrar narração Kokoro TTS, câmera 2.5D (zoom/pan) e micro-impacto squash & stretch nas trocas de pose.

- Empacotar o Motor 1-Clique (preparar_episodio.py + produzir.bat): Unificar validação pré-voo, higienização de assets, geração de áudio Kokoro, importação headless no Godot e render final MP4 em execução desatendida.

- Validar Nicho Piloto em Inglês (@radar-nichos): Rodar a matriz de demanda e RPM para travar os temas da primeira temporada voltada à monetização em dólar antes de 01/02/2027.

## Histórico Consolidado (19/11/2026 a 27/11/2026)

- 27/11/2026 — Avaliação de Guinada para Sprite Sheets & Criação da Skill radar-nichos:

- Criada a skill radar-nichos com matriz de 5 pilares e protocolo de kill switch.

- Após testes da OS #02 com rig articulado de 17 ossos (EasyIK), decidiu-se migrar para Sprite Sheets (AnimatedSprite2D / grade 4x2) para destravar fluidez comercial, expressividade facial e velocidade de produção sem perder a infraestrutura Godot 4 + FFmpeg.

- 23/11/2026 — Ciclos de Teste e Benchmarks de Imagem:

- Auditados EP003 a EP006 pelo @auditor-youtube.

- Benchmark local na RTX 3060 12GB VRAM: SD 3.5 Large FP8 reprovado por estourar VRAM na cena 15; Z-Image Turbo INT8 validado para cenários rápidos (~5 GB VRAM), mas sem trava nativa de identidade facial/roupa com cfg=1.0; validado SDXL + IP-Adapter Plus no ComfyUI (CFG 5.5–7.0).

- Definido o conceito de Bible Pack e a regra editorial Anti-Apostila.

- 19/11/2026 — Fundação do Projeto (FabricaHistoria/):

- Definida arquitetura determinística local (sem geradores de vídeo por IA), separando pesquisa/roteiro na nuvem (Gemini Web + Drive espelhado) da renderização local em Python/Godot/FFmpeg.

- Hardware & Plano: Windows 11, GPU local (RTX 3060 12GB / upgrade RTX 5060 8GB), assinatura Gemini Plus com upgrade planejado para Gemini Pro após 30/11/2026.
