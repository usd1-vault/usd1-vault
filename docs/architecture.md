# Arquitetura proposta — USD1 Vault

**Estado:** proposta preliminar; não implementada nem auditada.

## Parâmetros planejados

| Parâmetro | Proposta |
|---|---:|
| Rede | Solana |
| Padrão | SPL Token |
| Decimais | 6 |
| Oferta total | 100.000.000.000 USD1 |
| Cofre USDT | 50.000.000.000 USD1 |
| Cofre USDC | 50.000.000.000 USD1 |
| Depósito | Sem taxa |
| Devolução | Taxa proposta de 0,1% |

## Separação dos cofres

- Depósitos de USDT só podem liberar USD1 do cofre USDT.
- Depósitos de USDC só podem liberar USD1 do cofre USDC.
- A devolução de USD1 deve pagar o ativo correspondente ao cofre utilizado.
- USD1 devolvido retorna ao cofre correspondente.
- A taxa de devolução proposta é de 0,1%, com destino a uma carteira de taxas divulgada.

## Controles e segurança propostos

- Validar os mint addresses oficiais de USDT e USDC na Solana.
- Validar programa de token, contas, autoridades e saldos.
- Implementar proteção contra chamadas repetidas, inconsistências contábeis e saques acima do saldo.
- Usar multisig para funções administrativas sensíveis.
- Testar em devnet e realizar auditoria independente antes de mainnet.
- A desativação definitiva da taxa, se mantida, deverá ser irreversível e testada.

## Limitações e riscos

Esta proposta não comprova reservas externas nem garante que USD1 será negociado por US$ 1. O valor de mercado depende de liquidez, confiança, mecanismos efetivamente implementados e riscos dos ativos subjacentes. USDT e USDC podem sofrer depeg, restrições ou problemas de emissor/custódia.

## Pendências antes da implementação

1. Confirmar os mint addresses oficiais dos ativos aceitos.
2. Definir integralmente o fluxo de depósito, emissão, devolução e contabilização da taxa.
3. Especificar os programas e contas Solana.
4. Definir governança, multisig e recuperação operacional.
5. Criar testes unitários, integração e cenários de falha.
6. Auditar o código e revisar os aspectos jurídicos/regulatórios.
