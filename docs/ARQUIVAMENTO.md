# Política de arquivamento — proposta operacional 2026-12-03

## Destinos
- D:\Fabrica: produção ativa; não armazenar temporários diretamente em pasta sincronizada.
- [Drive da Fábrica](https://drive.google.com/drive/folders/1gZKcPBIeKOH_J8PQfMvaHSS0egOAcGKS): acervo pesado, mídia, comunicação.
- [Arquivo e backups](https://drive.google.com/drive/folders/1LWLTwPRZYSyPqd9ca7EnTRaSQwBiIzpl):
  - [Pacotes de episódios](https://drive.google.com/drive/folders/1L13FTN2-gFklpQ6B4eCWMwJmYOpeTQyC)
  - [Snapshots de bibliotecas](https://drive.google.com/drive/folders/1MSgec51p0uQrRqsDWrkuvqRbC1t64MbI)
  - [Backups de código e memória](https://drive.google.com/drive/folders/1c-YOdn0xEnBRpNnFVhIzoQKbRstrVWCw)
  - [Evidências e benchmarks](https://drive.google.com/drive/folders/1DPqnVb6gmmyvlPsQu9rGOa4ADkYAnl4a)
- GitHub privado: versionamento de código, documentos, skills, manifests e memória. Não versionar modelos, vídeos de referência, credenciais ou caches.

## Carteiro (a implementar)
Após aprovação de episódio/snapshot, inventariar arquivos elegíveis, gerar manifesto com caminhos, tamanhos e hashes, transferir e verificar integridade por método suportado. Registrar URL/ID remoto, versão, estado e falhas. Retentar com limite; operação idempotente. Não excluir a cópia local sem autorização e validação de restauração. Arquivos insubstituíveis devem manter cópia independente.

## Bibliotecário (a implementar)
Indexar assets, mecânicas, episódios, decisões e versões. Registrar origem e estado de homologação. Atualizar memória consolidada sem apagar registros autorais. Permitir retomada por qualquer agente.

## Migração inicial
Inventariar repositórios locais e D:\Fabrica sem apagar nem mover arquivos. Não executar git add indiscriminado. Verificar segredos, tamanho, procedência e .gitignore; selecionar arquivos autorais/necessários. Importar memórias anteriores preservando conteúdo, autoria e datas. Usar clone separado se houver risco de conflito com o trabalho em andamento. Verificar commits e restauração antes de qualquer limpeza.

Status: estrutura de Drive criada; automação e migração local pendentes.
