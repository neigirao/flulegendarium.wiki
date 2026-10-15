# Lendas do Flu - documentação

Entrada para manutenção do app. Atualizado em 15/10/2026.

## Comece aqui

- [Estado atual](https://github.com/neigirao/flulegendarium/wiki/Estado%E2%80%90atual): administração, exclusão no escopo do Lendas, privacidade, build e gates antes de release.
- [README e setup](https://github.com/neigirao/flulegendarium/blob/main/README.md)
- [Arquitetura](https://github.com/neigirao/flulegendarium/blob/main/docs/ARCHITECTURE.md)
- [Contribuição e validação](https://github.com/neigirao/flulegendarium/blob/main/docs/CONTRIBUTING.md)
- [Guia de manutenção assistida](https://github.com/neigirao/flulegendarium/blob/main/docs/AI_GUIDE.md)
- [Triagem de erros](https://github.com/neigirao/flulegendarium/blob/main/docs/ERROR_TRIAGE.md)
- [Fluxo do jogo](https://github.com/neigirao/flulegendarium/blob/main/docs/GAME_FLOW.md)
- [iOS, OAuth e distribuição](https://github.com/neigirao/flulegendarium/blob/main/docs/mobile-ios.md)
- [Arte nativa](https://github.com/neigirao/flulegendarium/blob/main/docs/native-artwork.md)
- [Índice completo de documentos e decisões](https://github.com/neigirao/flulegendarium/tree/main/docs)

## Limites que não podem se perder

- Main, site publicado, banco, funções implantadas e binário instalado são estados diferentes.
- O backend é compartilhado. A exclusão do Lendas preserva o Auth global; não apagar contas de outros projetos.
- SQL real, teste destrutivo, deploy, build e publicação exigem autorização e verificação próprias.
- Não incluir segredos, dados pessoais ou conteúdo privado em documentação, logs ou imagens.

## Como manter esta wiki

O documento versionado no repositório é a base técnica. Ao mudar comportamento, atualizar também a página correspondente nesta wiki e conferir os links. Documentos antigos de auditoria/proposta permanecem como histórico, não prova de implantação. Não rodar build ou publish só para atualizar documentação.