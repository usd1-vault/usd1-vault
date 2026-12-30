# USD1 Vault

**USD1 Vault (USD1)** é um projeto em planejamento para a rede Solana.

> **Status:** em desenvolvimento. O token e os cofres descritos neste repositório ainda não devem ser considerados implantados ou operacionais.

## Escopo proposto

- Token SPL com 6 casas decimais.
- Oferta total proposta: 100.000.000.000 USD1.
- Dois cofres independentes, um associado a USDT e outro a USDC.
- Emissão de USD1 condicionada ao depósito do ativo correspondente.
- Devolução de USD1 pelo ativo correspondente, com taxa proposta de 0,1%, sujeita às regras finais e à implementação.
- Revisão de segurança, testes e auditoria antes de qualquer implantação em mainnet.

## Avisos importantes

A presença de USD1 em cofres não constitui, por si só, lastro financeiro externo nem garante preço de mercado de US$ 1. USDT e USDC também possuem riscos próprios, inclusive risco de emissor, custódia, liquidez e perda de paridade.

Nenhum endereço de mint, programa, cofre ou autoridade deve ser considerado oficial até ser publicado e verificado neste repositório.

## Estrutura

- `metadata.json`: metadados preliminares do token.
- `docs/architecture.md`: arquitetura e regras propostas.
- `programs/README.md`: planejamento dos programas on-chain.

## Segurança e conformidade

Não envie chaves privadas, seed phrases, arquivos de carteira ou credenciais para este repositório. Antes de qualquer oferta ou operação pública, serão necessárias revisão técnica independente e avaliação jurídica/regulatória aplicável.
