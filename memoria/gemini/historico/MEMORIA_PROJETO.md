<!-- Transcrição textual histórica do Google Docs por ChatGPT em 2026-12-03. Título original: MEMORIA_PROJETO.md. Fonte: https://docs.google.com/document/d/1S12kvzmznEuU6f0ZmTjNl58giEA-u9BvX0Pzq_LpD84/edit . Revisão: AHj4eMSaUgXX0RiTCs_3quvOcJdBQGBeNUHXsgokWK119budpU2GFRtSbduwIdPJe7trxnBqf5mdfQ5u5QL-_Ifba1v5eGyOQghuslowGJw. Preserva o texto retornado; formatação nativa, links internos e elementos não textuais podem não ser reproduzidos. Não é especificação vigente nem validação das afirmações históricas. -->

# Memória Viva do Projeto — Fábrica de História

Instrução para futuros agentes/sessões: Leia este arquivo e o ESCOPO_PROJETO.md antes de continuar qualquer tarefa. Sempre que uma etapa for concluída ou uma decisão arquitetural mudar, atualize este arquivo para manter o histórico contínuo.

## 1. Status Atual (23/11/2026)

- Arquitetura visual migrada: Migração de SVGs estáticos para geração neural 2D expressiva local (C:\Fabrica\ na RTX 3060 12GB VRAM) + voz local com Kokoro TTS + renderização FFmpeg NVENC.

- Ciclo de testes realizados: EP003, EP004, EP005 e EP006 auditados pelo @auditor-youtube (nota de corte 8.5), além de benchmark cronológico do SD 3.5 Large FP8 (reprovado por estourar 12GB VRAM e fazer swap na cena 15) e validação do Z-Image Turbo INT8 (rápido, ~5GB VRAM, mas sem engate nativo de identidade visual e ignorando Negative Prompt com cfg=1.0).

- Skills do Gemini: Skill Mestra criada e salva na conta Gemini: showrunner-brasil (além da auditor-youtube).

## 2. Decisões Arquiteturais Travadas (Padrão Oficial da Fábrica)

- Linha Editorial Oficial (Regra Anti-Apostila / Estilo Eduardo Bueno - Peninha): Pesquisa documental profunda em fontes primárias (cartas da época, degredados, desertores, bastidores econômicos), narrativa irônica e conversada escrita para ser ouvida, e gancho crítico ('Espelho Torto') conectando contradições históricas ao Brasil atual.

- Pré-Produção por Temporada ('Bible Pack' de 40 a 50 PNGs fixos): Antes de gerar o Episódio 1 de qualquer arco (ex: Descobrimento do Brasil), criar e travar em C:\Fabrica\assets_temporada\ os cards PNG de Elenco Histórico Principal (10-12), NPCs Padronizados (10-12), Embarcações/Veículos (5-8) e Cenários-Mestre (12-15).

- Separação Absoluta entre Ouvido e Olhos no episodio.json:

- Trilha A ('texto_kokoro'): Texto corrido oral com normalização fonética para o Kokoro TTS.

- Trilha B ('briefing_imagem'): Planta baixa visual objetiva e minimalista (lógica Google Ads: o que entra e bloqueios negativos explícitos contra anacronismos e texto escrito), proibindo resumos abstratos do enredo.

- Contrato de 8 Campos + Engate Nativo SDXL + IP-Adapter: Migração para SDXL + IP-Adapter Plus no ComfyUI (CFG 5.5 a 7.0) para injetar nativamente o PNG do personagem oficial e o cenário-mestre (ou frame anterior para continuidade de sequência), eliminando troca de roupa/rosto e obediência rigorosa ao Negative Prompt.

- Operação Agêntica (Laboratório vs. Linha Oficial): Testes de bancada atuais rodam no terminal local (Freebuff/DeepSeek) sem loop visual local; na produção oficial com LLM multimodal (Gemini Pro/Ultra), o agente audita o lote de imagens antes do render e dispara --forcar-cena em tempo real.

## 3. Estado Atual e Próximos Passos Imediatos

- Em execução agora no terminal local (C:\Fabrica\): Implantação da skill local C:\Fabrica\skills\showrunner-brasil\SKILL.md, configuração do motor SDXL + IP-Adapter no ComfyUI e teste de bancada em C:\Fabrica\teste_ipadapter\ (cabral.png + cena_a.jpg na sala de mapas + cena_b.jpg no convés com indígenas dormindo no tapete).

- Próximo Passo 1: Receber e auditar as 3 imagens do teste de bancada SDXL + IP-Adapter para confirmar trava de identidade e qualidade 2D.

- Próximo Passo 2: Gerar o Bible Pack completo (40-50 PNGs) da Temporada 1 (Descobrimento do Brasil: de Lisboa a Porto Seguro) e rodar o primeiro episódio completo no novo padrão.

## Histórico Base (19/11/2026)

- Fase: Planejamento concluído e estrutura de diretórios criada no Google Drive (FabricaHistoria/).

- Hardware e Assinaturas do Diretor (Adilson):

- GPU Local: NVIDIA RTX 3060 (12 GB VRAM) no Windows 11.

- Janela de trabalho diária: ~2 horas à noite (após expediente CLT, academia e faculdade de ADS).

- Assinatura Google: Plano Plus ativo agora (usando 3.8 Flash no CLI para economizar cota) com upgrade agendado para Gemini Pro a partir de 30/11/2026.

- Regra de ferramenta: 100% ecossistema Google (sem ferramentas externas de IA).

- Sem gerador de vídeo por IA: Após análise técnica do vídeo de referência (Bento no Apocalipse — mR3tDgl2jYA), confirmou-se que a animação é 100% vetorial 2D minimalista controlada por código/keyframes. Decidiu-se usar Python puro (CairoSVG + OpenCV + Librosa + Faster-Whisper + FFmpeg + Pydantic) para garantir determinismo, velocidade e cache por cena.

- Separação Nuvem vs. Local:

- Gemini Web (Gem do Canal): Faz pesquisa histórica e gera roteiros (episodio.json), usando a franquia do chat diário.

- Google Drive (Espelhado no Windows): Ponte de comunicação entre o Gem e o PC.

- Gemini CLI (com Skills): Opera localmente apenas na geração de SVGs, execução dos scripts e aplicação de revisões.

- Motor de Voz Local: VoiceStudio (motor OmniVoice) rodando offline na RTX 3060 (~5,5 GB VRAM) para narração em PT-BR legítimo (e futuro EN) a custo zero.

- Rigor Documental: Todo episódio exige dossiê prévio com livros/fontes verificadas; o personagem fictício é apenas testemunha ocular passiva.
