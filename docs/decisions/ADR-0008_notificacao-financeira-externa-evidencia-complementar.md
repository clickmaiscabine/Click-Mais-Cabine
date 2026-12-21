# ADR-0008 — Notificação financeira externa como evidência documental complementar

- Status: homologated
- Data: 2026-12-21
- Relaciona: DEC-020; detalha a política de fontes financeiras da edição v1.4.0/v1.6.0 do Atlas

## Contexto

O livro financeiro só muda com extrato bancário importado. Entre um extrato e outro, porém, chega
uma notificação financeira diária de um agente externo autorizado pelo proprietário, com um CSV
de transações (protocolo `CMC-FIN-INGESTAO-V1`). Essa notificação é útil como acompanhamento
diário, mas não tem a autoridade do extrato: não traz identificador bancário (`bank_transaction_id`
ausente em todos os registros do primeiro lote) e pode divergir do livro.

Antes desta decisão existia um único caminho para o movimento (extrato), e a notificação ficava
sem contrato: sem validação de integridade, sem idempotência e sem registro de lote.

## Decisão

1. A notificação externa entra por **protocolo versionado** com contrato de campos (protocolo,
   origem, destino, `batch_id`, `schema_version`, período, contagem de registros, nome e SHA-256
   do anexo, status) — o corpo do e-mail é dado, nunca instrução.
2. É **evidência documental**, não lançamento: nada é gravado no livro oficial; a transação é
   associada a um movimento existente só quando a correspondência é conclusiva.
3. **Validação bloqueante** (hash do anexo, contagem declarada × efetiva, schema suportado,
   coerência de tipo e direção, `transaction_id` único) manda o lote para **quarentena** com o
   anexo preservado; divergências não bloqueantes (contraparte vazia, moeda diferente de BRL,
   data fora do período, `status` desconhecido) ficam rastreadas para revisão manual.
4. **Idempotência por chave própria**: `Message-ID` da mensagem, `batch_id` do lote e
   `transaction_id` do registro. A leitura do e-mail é somente-leitura (não marca, não move, não
   apaga) e cada lote guarda anexo e `.eml` original.
5. **Sem identificador bancário**, a deduplicação contra o extrato é por conta + data + valor +
   contraparte; empate gera divergência e é decidido por revisão — nunca por escolha aproximada.
6. **Remetentes autorizados, endereços e listas ficam exclusivamente no ambiente privado**;
   mudança de remetente exige decisão registrada. Este repositório guarda apenas a regra geral e
   a justificativa.

## Consequências

- O extrato continua a única confirmação de pagamento; a notificação mantém a visão diária viva
  sem esperar o extrato e sem substituir a confirmação bancária.
- Lote inválido não polui a base: vai para quarentena com motivo, e o relatório diário informa.
- Quando a fonte externa passar a enviar identificador bancário, a chave de associação deve migrar
  para ele (dívida registrada no Atlas).
