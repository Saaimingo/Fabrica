<!-- Transcrição textual histórica do Google Docs por ChatGPT em 2026-12-03. Título original: MEMORIA_PROJETO V2.md. Fonte: https://docs.google.com/document/d/1NviBk9sHSMpgt3EE08j8IBrB-4fK_uNGYIyMuBMhKQo/edit . Revisão: AHj4eMRYRj-2gIFZLgdMem5iSZtE6VEVrxvRPevz3YgmVXYmggR8WyUKzl7Aw5O6v0BVM943DC2_lYMTOqvBUkusRCfOS-EEaEE-OutK85g. Preserva o texto retornado; formatação nativa, links internos e elementos não textuais podem não ser reproduzidos. Não é especificação vigente nem validação das afirmações históricas. -->

# Memória Viva do Projeto — Fábrica de Canais & Conteúdo Animado

Instrução para futuros agentes/sessões: Leia este arquivo antes de continuar qualquer tarefa. Sempre que uma etapa for concluída ou uma decisão arquitetural mudar, atualize este arquivo para manter o histórico contínuo.

## 1. Status Atual (27/11/2026)

- Visão de Negócio Consolidada (Fábrica Multi-Nicho Recorrente): O projeto evoluiu de um canal único de História do Brasil para uma fábrica escalável de canais automatizados (meta financeira: escada US$ 500 → US$ 1.000 → US$ 2.000+/mês no mercado de língua inglesa/europeu via YPP), operando cada canal como um ativo financeiro com ciclo de vida definido (incubação, escala e encerramento frio/kill switch quando entra em declínio).

- Motor Visual Local (C:\Fabrica\estudio\StickmanEngine\):

- Engine: Godot 4 renderizando deterministicamente a 24 fps em 1920x1080 via FFmpeg NVENC (h264_nvenc, yuv420p).

- OS #01 (Esqueleto & Mecânica Base — Lacrada): Rig articulado de 17 ossos com EasyIK validado e aprovado pelo @auditor-youtube (média 8.6/10) após selagem das juntas, ancoragem no chão (y = 190) e espelhamento.

- OS #02 (Vestiário Modular & Elenco — Em Auditoria): Implementados cabides modulares (Hanger_*), expressões faciais minimalistas e presets JSON (dom_pedro.json, detetive_moderno.json, vitima_terror.json), com render de teste gerado em exports/teste_elenco.mp4 (aguardando inspeção visual detalhada para decidir ajustes finos ou migração para Sprite Sheets).

- Guinada Arquitetural em Avaliação (27/11/2026): Avaliada a transição de animação procedural complexa por esqueleto/IK (onde agentes sem visão encontram teto de fluidez motora) para arquitetura leve baseada em Sprite Sheets / Frame-Swap (AnimatedSprite2D com Hframes/Vframes, corte seco snappy com micro-impacto squash & stretch, boca/olhos sincronizados, cenários em paralaxe 2.5D e câmera dinâmica), mantendo 100% da infraestrutura Godot 4 já construída.

- Skills Ativas na Conta Gemini:

- radar-nichos (criada em 27/11/2026): Matriz comparativa de 5 pilares (Demanda/Trends, Outliers de canais novos < 6 meses, Teto de RPM/Monetização, Aderência à esteira visual e Velocidade para meta financeira) + protocolo de ciclo de vida e kill switch.

- auditor-youtube: Auditoria multimodal de vídeos renderizados contra régua comercial (nota de corte 8.5).

- showrunner-brasil e fábrica-de-história-roteirista-showrunner-canal-brasil: Pesquisa documental anti-apostila (estilo Eduardo Bueno / Peninha) e estruturação de roteiros em episodio.json.

## 2. Decisões Arquiteturais e de Negócio Travadas

- Modelo de Fábrica & Ciclo de Vida de Ativos (@radar-nichos): Nenhum canal é tratado com apego emocional. Valida-se o nicho antes da produção (corte >= 7.5 na matriz), valida-se retenção/CTR na incubação (meses 1–2), escala-se o vencedor e aciona-se o kill switch (encerrando produção ativa e deixando o acervo em cauda longa passiva) após 60–90 dias de queda sem recuperação para realocar a esteira em novo nicho.

- Alinhamento às Regras de Monetização YouTube (Nov/2026 e Fev/2027): Foco em personagens autorais consistentes e narrativa original (100% aprovados na política contra inauthentic content / AI slop), com janela estratégica para monetizar o canal em inglês antes de 01/02/2027 (quando a régua para novos canais sobe de 4.000 para 8.000 horas assistidas).

- Estética Visual Stickman Profissional (Anti-Cartoon / Anti-Saturação): Paleta fosca/dessaturada (evitando cores berrantes que escondem a leitura corporal), traço preto uniforme (4px), feições minimalistas de stickman (pontos cheios, sobrancelhas limpas, silhuetas simples de cabelo/barba sem preenchimento pesado) e movimentos travados com impacto (snappy poses) em vez de interpolação frouxa.

- Separação Absoluta entre Ouvido e Olhos no episodio.json:

- Trilha A (texto_kokoro): Texto corrido oral com normalização fonética para TTS local.

- Trilha B (briefing_imagem): Planta baixa visual objetiva e minimalista (o que entra em cena e bloqueios negativos explícitos), proibindo resumos abstratos.

- Execução Agêntica em Blocos e Auditoria Visual: Ordens de serviço executadas em blocos sequenciais com checkpoints headless e auditoria visual multi-frame antes de considerar qualquer etapa concluída.

## 3. Próximos Passos Imediatos

- Auditoria de teste_elenco.mp4: Receber o vídeo renderizado da OS #02 e inspecionar quadro a quadro (fluidez corporal, saturação da paleta das roupas, peso de cabelo/barba/sobrancelhas).

- Decisão de Arquitetura Visual (Ajuste Fino vs. Sprite Sheets):

- Se o ajuste de paleta fosca + poses secas (snappy) resolver o visual atual, fechar OS #02-B e avançar para OS #03 (Palco, Cenários 2.5D, Câmera e Sound Design).

- Se a mecânica de esqueleto continuar limitando o acabamento comercial, virar a chave imediatamente para Sprite Sheets em grade (Hframes/Vframes) geradas localmente (ou via vetor SVG/Python) sobre o mesmo motor Godot 4.

- Validação de Nicho Piloto (@radar-nichos): Com o padrão visual aprovado, rodar a matriz de demanda e RPM para travar os temas dos primeiros episódios (canal PT-BR de validação e canal EN de monetização em dólar).

## Histórico Consolidado (19/11/2026 a 23/11/2026)

- 23/11/2026 — Ciclos de Teste e Benchmarks de Imagem:

- Auditados EP003 a EP006 pelo @auditor-youtube.

- Benchmark local na RTX 3060 12GB VRAM: SD 3.5 Large FP8 reprovado por estourar VRAM na cena 15; Z-Image Turbo INT8 validado para cenários rápidos (~5 GB VRAM), mas sem trava nativa de identidade facial/roupa com cfg=1.0; validado SDXL + IP-Adapter Plus no ComfyUI (CFG 5.5–7.0) para consistência de personagens e cenários.

- Definido o conceito de Bible Pack (40–50 PNGs fixos por temporada em C:\Fabrica\assets_temporada\) e a regra editorial Anti-Apostila (fontes primárias + gancho crítico Espelho Torto).

- 19/11/2026 — Fundação do Projeto (FabricaHistoria/):

- Definida arquitetura determinística local (sem geradores de vídeo por IA), separando pesquisa/roteiro na nuvem (Gemini Web + Drive espelhado) da renderização local em Python/Godot/FFmpeg NVENC.

- Hardware & Plano: Windows 11, GPU local (RTX 3060 12GB / upgrade RTX 5060 8GB), janela diária de ~2h à noite, assinatura Gemini Plus com upgrade planejado para Gemini Pro após 30/11/2026.
