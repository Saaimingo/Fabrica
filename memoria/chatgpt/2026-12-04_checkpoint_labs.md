# Checkpoint LABS — noite de 03 para 04/12/2026

Autor da consolidação: ChatGPT (Tubarão). Fonte: relatos do fundador e relatórios FreeBuff/DeepSeek colados na conversa. Não é auditoria independente dos arquivos locais ou do Drive.

## Direção aprovada pelo fundador
O produto externo é o vídeo; a capacidade de produção é patrimônio interno. Objetivo: animação estilizada convincente, com continuidade de filme de 9–12 minutos, não perfeição de grande estúdio. Duas bibliotecas de produção (visual e mecânica) e material didático complementar. A skill global deve ser pacote de competência: teoria, código executável, mecânicas, exemplos, testes e receitas de composição; importar capacidades existentes em vez de reprogramar movimentos. Aprender, experimentar, demonstrar, aplicar e registrar. Não confundir estudo em sessão com treinamento permanente do modelo.

## Evolução do LABS 01
- FreeBuff/DeepSeek V4.1 Flash Efficient implementou v0.4 a partir do catálogo dos Shorts. 16 mecânicas parametrizáveis, rig, palco, objetos, bancada HTML. A primeira demonstração foi rejeitada como produto final pelo fundador: bonecos amassados, derrapagem, arremessos, colisões com árvore, postura inicial/final e ações incompletas. Estimativa subjetiva do fundador de 50–60% de acerto; não métrica formal.
- O Editor de Curvas original (https://claude.ai/artifact/H2ECMZMyxy2qruahwcCGYR) não era acessível por fetch. Fundador extraiu HTML interno pelo navegador; ChatGPT preparou motion_graphs.html local removendo hospedagem e dependências externas, preservando matemática. O agente reportou leitura integral do arquivo realmente localizado em Downloads/motion_graphs.html, não C:\Fabrica\motion_graphs.html; arquivado no espelho. Não afirmar manipulação interativa do artifact hospedado.
- Funções estudadas: mk, bez, picos, norm, segOf, bz, dbz, solve, at, curvePts, peak, bezStr, split, ease. Bézier em tempo×valor, velocidade dv/dt, influências entrada/saída, 17 presets, hold, múltiplas chaves. Curvas não resolvem anatomia, colisão ou equilíbrio por si.
- Correção sistêmica relatada: testes antigos verificavam alcance externo, não flexão excessiva. Limite de dobramento dos braços e encenação dos pés em poses sentadas/deitadas. Auditoria de 241 quadros × 16 mecânicas. Ângulo interno mínimo do joelho antes→depois (graus): grab_throw 8,3→66,5; wake_startle 25,6→70,5; throw_ally 44,3→67,9; fall_impact 45,6→54,9; kick 44,1→51,9; hide_peek 50,8→57,3. Cotovelo mínimo reportado de 3,7° para 47,1° em dez mecânicas. São métricas reportadas, não confirmação visual; limites de 35°/24° e razão perna ≥0,45 são critérios atuais do rig, não leis anatômicas universais.
- Snapshot library/v0.4.0-pre-refino preservado, MD5 idêntico ao checkpoint 55/55 segundo agente.
- Último checkpoint: 6 módulos, incluindo src/15-motion.mjs integrado ao build; dist e bancada regenerados; node tools/verify_v04.mjs = 58/58, exit 0. Foot-lock 0,0000 px, maçaneta 0,00 px e zero NaN relatados. Curvas aplicadas a kick, notice_startle, wake_startle (3/16). Restam 13; avaliar estalo de wake_startle (pico 2,8×, pode estar rápido demais). A bancada nova só passou teste de fumaça. Sem homologação visual.

## LABS 02: formação técnica
Missão enviada ao agente: estudar referências, executar e manipular exemplos quando disponível, compreender causas, praticar quando necessário, integrar ao patrimônio sem reconstrução desnecessária. Não começar episódio completo. Referências:
1. Stick Motion https://github.com/cafermutluozkan/stick-motion (MIT, commit curto reportado 6315c09). Disciplina estudada, comparação do rig registrada.
2. Ryan Juckett IK https://www.ryanjuckett.com/analytic-two-bone-ik-in-2d/ e https://www.ryanjuckett.com/rj_demo_ik/ — pendente.
3. Movement Studies https://github.com/htlin222/walk-cycle-animation (905d9f5); https://htlin222.github.io/walk-cycle-animation/ — clonado, pendente.
4. Matter.js https://github.com/liabru/matter-js (b8ee71c, MIT); https://brm.io/matter-js/demo/ — clonado, pendente.
5. Editor de Curvas do LABS (link acima), HTML local — estudo de código efetuado, aplicação parcial.
6. Animation Primitives https://github.com/kai-denrei/animation-primitives (36fa938); https://kai-denrei.github.io/animation-primitives/ — clonado, pendente.
Quatro clones reportados. Licenças de Movement Studies e Animation Primitives não confirmadas; estudar princípios, não presumir autorização de incorporar código. Não executar código externo sem inspeção pertinente.

## Skill global proposta: fabrica-animation
SKILL.md orienta seleção, parametrização, composição, verificação e reutilização. knowledge/, runtime/, mechanics/, assets/, recipes/, examples/, tests/, tools/, references/ (estrutura conceitual; adaptar sem duplicar bibliotecas). Receitas devem transportar estado entre ações: pose, posição, velocidade, orientação, contatos, objetos, expressão e ambiente. Três provas integradas: caminhada/frenagem/recuperação, manipulação/arremesso/recuperação, queda/colisão/reação. Validar vídeo em velocidade normal e reduzida, início/meio/fim; testes numéricos não equivalem a homologação. Exame final por outro agente em sessão nova com pacote e roteiro inédito, sem reinventar rig. Não declarar skill concluída.

## Armazenamento e retomada
D: voltou e desconectou durante build, patches precisaram ser reaplicados e conferidos. Causa física ainda desconhecida.
Raiz operacional reportada: D:\Fabrica\03_PROVAS_E_SANDBOX\LABS_01.
Espelho reportado (43 arquivos): G:\Meu Drive\FabricaHistoria\06_arquivo_e_backups\LABS_01_v0.4_2026-12-03\ — biblioteca, snapshot, docs, tools, HTML, notas e auditorias. Não verificado independentemente pelo ChatGPT; não excluir originais.
Arquivos de retomada: library/v0.4/docs/RETOMADA.md, docs/motion_study.md (dentro da v0.4), README.md da v0.4; tools/measure_motion.mjs, tools/verify_v04.mjs; LABS_02/notes/01_stick_motion.md e LABS_02/probe/posture_audit.mjs. Localizar LABS_02 pela estrutura real.
Recomendação ChatGPT: Drive como patrimônio permanente, GitHub como código/skills/memória versionados, disco local saudável como operação. Decisão definitiva da localização oficial ainda não explicitamente confirmada pelo fundador. Evitar trabalho pesado no D instável.
Retomada: ler RETOMADA.md; se D indisponível, localizar espelho do Drive e restaurar para área de trabalho saudável sem sobrescrever patrimônio. Confirmar integridade e sincronização. Prosseguir formação e provas integradas; aplicar curvas restantes conforme adequação, sem sacrificar contato ou anatomia. Assistir à bancada corrigida. Registrar aprendizado na skill e histórico. Não repetir varreduras antigas ou iniciar episódio completo.
Este commit registra conhecimento e estado, não importa o código local nem confirma que o backup contém todos os bytes.
