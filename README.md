# Ethereum Elections dApp

dApp de eleições on-chain. Uma `ElectionFactory` cria eleições com fases de indicação de candidatos, agendamento, votação e apuração. Os votos usam provas de conhecimento zero (Semaphore) e criptografia com commit/reveal.

## Estrutura

Monorepo pnpm:

| Pacote | Descrição |
| --- | --- |
| `packages/contracts` | Contratos Solidity, testes e módulos de deploy (Hardhat 3 + viem) |
| `packages/frontend` | SPA em React + Vite, publicada no GitHub Pages |
| `packages/shared` | Criptografia do voto, usada pelos testes dos contratos e pelo frontend |

## Fases de uma eleição

1. **Nomination:** os presidentes dos partidos indicam candidatos.
2. **Scheduled:** a eleição aguarda o início da votação.
3. **Voting:** os eleitores votam.
4. **Tally:** os votos são revelados e apurados.

Ordem exigida: `agora < nominationEnd <= votingStart < votingEnd`. Não há duração mínima por fase.

## Começando

Requisitos: Node.js e pnpm.

```sh
pnpm install
pnpm contracts:compile
pnpm contracts:export-abis   # copia os ABIs para o frontend
pnpm frontend:dev
```

Para rodar com uma blockchain local:

```sh
pnpm contracts:node:local     # em um terminal
pnpm contracts:deploy:local   # em outro
```

## Scripts

```
pnpm frontend:dev        servidor de desenvolvimento do frontend
pnpm frontend:build      typecheck + build de produção
pnpm frontend:test       testes do frontend (vitest)
pnpm shared:test         testes do shared (os de tlock da drand precisam de internet)
pnpm contracts:compile   compila os contratos
pnpm contracts:test      testes Solidity + integração em TypeScript
```

## Deploy

O frontend é publicado no GitHub Pages a cada push na `main` (`.github/workflows/deploy.yml`). A configuração pública (`VITE_CHAIN_ID`, `VITE_FACTORY_ADDRESS`, `VITE_RPC_HTTP_URL` etc.) fica em Settings > Secrets and variables > Actions > Variables. Tudo que começa com `VITE_` fica visível no site, então não coloque chaves privadas ali.

## Commits

O hook de pre-commit (husky) roda `fallow audit` e os testes dos pacotes afetados. Para pular uma vez: `git commit --no-verify`.

## Licença

[MIT](LICENSE).
