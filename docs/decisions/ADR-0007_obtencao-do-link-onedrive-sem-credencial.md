# ADR-0007 — Obtenção do link do OneDrive sem credencial no fluxo pós-evento

- Status: homologated
- Data: 2026-12-06
- Substitui: implementação do resolvedor descrita em ADR-0004 (a decisão de produto continua a mesma de DEC-016)

## Contexto

ADR-0004 estabelece o OneDrive como repositório canônico da mídia pós-evento e DEC-016 fixa o
escopo do link: “qualquer pessoa com o link”, somente visualização, download permitido.

O mecanismo implementado até 05/12/2026 obtinha esse link por automação de navegador
(Playwright + perfil persistente do Edge), o que exigia um login manual do dono no perfil do
robô. Medição de 02/12 a 05/12/2026: **21 rodadas, zero links criados, zero envios** — todas as
tentativas terminaram em `sem_sessao`. O fluxo produzia boletim verde de agendamento sem
nenhuma entrega efetiva, e a correção do problema dependia de uma pessoa fazer login.

A pasta do evento, porém, vive no OneDrive do Windows **na mesma máquina**, sincronizada por um
cliente que já está autenticado. O próprio cliente expõe, no menu de contexto do Explorer, o
verbo **“Copiar Link”**, que cria (ou reaproveita) o link de compartilhamento e o coloca na área
de transferência — o mesmo caminho manual que o dono usava.

## Decisão

1. **O link é obtido localmente**, acionando o verbo “Copiar Link” do cliente do OneDrive via
   shell, por script versionado (`motor/onedrive/copiar_link.ps1`), chamado por
   `motor/onedrive.py::resolver_link`.
2. **O fluxo não mantém credencial própria.** Não há senha, OAuth, app registrado nem sessão de
   navegador. A autenticação usada é a do cliente do OneDrive já instalado e pareado na máquina.
3. **O escopo do link permanece o de DEC-016** (qualquer pessoa com o link, visualização,
   download permitido). Esta ADR muda *como* o link é obtido, não *o que* ele permite.
4. **O link é validado antes de sair**: HTTP 200–399 e abertura em navegador sem sessão,
   listando os arquivos da pasta. Link que não abre não é entregue.
5. **Falha do cliente ou do verbo é bloqueio de infraestrutura reportado**, nunca motivo para
   exigir login do dono. O resolvedor por navegador fica aposentado; não deve ser reativado.

## Estado mínimo

```text
pasta do evento pronta (AAAA-MM-DD)
  ↓
sidecars .xml removidos
  ↓
link copiado pelo cliente do OneDrive (sem credencial)
  ↓
link validado (HTTP + abertura anônima)
  ↓
mensagem enviada pelo número comercial (ack do servidor)
  ↓
delivery = sent
```

## Consequências

- Elimina o ponto único de falha que impedia toda entrega: a sessão de navegador do robô.
- O link passa a existir mesmo com o dono ausente — requisito para o fluxo ser automático.
- Dependência nova e explícita: o cliente do OneDrive precisa estar em execução na máquina.
  Cliente parado gera pendência reportada, não link errado.
- A Graph API deixa de ser requisito para esta função; se for adotada no futuro, entra como
  nova ADR e o resolvedor por shell permanece como alternativa.
- O token do link (`?e=`) pode variar entre chamadas para a mesma pasta; o identificador da
  pasta (`1drv.ms/f/c/<drive>/<item>`) é o que garante que se trata do evento certo.
