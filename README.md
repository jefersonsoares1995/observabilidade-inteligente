# Observabilidade Inteligente (n8n + RAG + MCP + IA)

## Problema e solução
Informações técnicas espalhadas tornam a investigação de falhas lenta e dependente de especialistas. Este protótipo recebe a ocorrência pelo Telegram, recupera documentação (RAG), consulta o histórico via MCP, classifica a severidade, recomenda ações, pede aprovação humana em casos graves e registra tudo. Os dados de exemplo são fictícios.

## Arquitetura
```mermaid
flowchart LR
 T[Telegram] --> P[Preparar] --> R[RAG] --> A[Agente IA] --> V[Validar] --> I{alta ou crítica?}
 I -- sim --> H[Aprovação humana] --> M[Resposta]
 I -- não --> M --> E[Telegram] --> L[(Google Sheets)]
 A <-- MCP --> S[Servidor MCP] --> Hs[(historico)]
```

## Principais nós
| Nó | Função |
|---|---|
| Carregar base / Documentos / Base vetorial (gravar) | Divide 6 documentos técnicos (Recursive Character Text Splitter) e gera os embeddings |
| Buscar na base (RAG) | Recupera os 3 trechos mais próximos |
| Agente de IA | Classifica, resume e recomenda |
| Servidor MCP + consultar_historico | Expõe o histórico como ferramenta |
| MCP Client - Historico | O agente consome a ferramenta |
| Validar resposta | Confere o JSON da IA e trata falhas |
| Aprovação humana | Aprovar/rejeitar no Telegram (alta e crítica) |
| Registrar execução | Grava o log na planilha |

## Tecnologias e fontes
n8n, OpenAI (gpt-4o-mini e embeddings), Simple Vector Store do n8n, MCP, Telegram, Google Sheets. Fontes: documentos técnicos (nó de código) e aba `historico`.

## Como executar
1. Envie `planilha_observabilidade.xlsx` ao Google Drive e use Arquivo > Salvar como Planilhas Google. Copie o ID da URL.
2. No Telegram, crie um bot com o @BotFather e obtenha seu chat ID (@userinfobot). Envie `/start` ao seu bot.
3. No n8n, importe `workflow_observabilidade.json` e selecione as credenciais Telegram, OpenAI e Google Sheets.
4. Cole o ID da planilha em **Registrar execucao** e **consultar_historico**, e o chat ID em **Telegram Trigger**.
5. Crie uma credencial Bearer Auth com um token longo e use a mesma em **Servidor MCP** e **MCP Client**.
6. Copie a Production URL do **Servidor MCP** para o campo Endpoint do **MCP Client**.
7. Ative (publique) o workflow.
8. Execute uma vez o gatilho **Carregar base**. Repita sempre que o n8n reiniciar (a base fica em memória).

O n8n precisa de URL pública com HTTPS.

## Testes
| Entrada no Telegram | Resultado esperado |
|---|---|
| Recebemos erro 429 ao enviar mensagens em massa | Severidade média, resposta direta |
| O banco está recusando conexões e o atendimento parou | Severidade crítica, pede aprovação |
| Deu erro | Pede mais informações |
| Mesmo teste com modelo inexistente no nó OpenAI | Registra status `falha` |

## Evidências
Salve os prints na pasta `evidencias/` com estes nomes.

![Workflow](<img width="1328" height="604" alt="01_workflow png" src="https://github.com/user-attachments/assets/4eb93909-01e5-44d5-8786-9bea4c852217" />
)
![Carga da base](<img width="625" height="315" alt="02_base png" src="https://github.com/user-attachments/assets/69a390e9-07c9-48b4-91ef-eced4eec2911" />
)
<img width="921" height="222" alt="fluxo" src="https://github.com/user-attachments/assets/7f5bff1f-7777-45ce-ac62-50993bb208a2" />

![Resposta direta](evidencias/03_resposta.png)
![Chamada MCP](evidencias/04_mcp.png)
![Aprovação](evidencias/05_aprovacao.png)
![Informação insuficiente](evidencias/06_insuficiente.png)
![Falha tratada](evidencias/07_falha.png)
![Log e painel](evidencias/08_painel.png)

## Indicadores (aba `painel`)
Total de execuções, falhas, taxa de sucesso técnico, casos sem informação, tempo médio, confiança média e ações aprovadas/rejeitadas. A confiança é autoavaliação da IA; a qualidade real deve ser conferida por uma pessoa.

## Segurança
- Credenciais somente no cofre do n8n; nunca no JSON ou no GitHub.
- Antes de publicar, confira que o JSON não tem seu chat ID, ID da planilha ou URL privada.
- Bot restrito ao chat autorizado e servidor MCP protegido por token.
- Não envie dados pessoais ou segredos nas ocorrências.
- A solução apenas recomenda; não executa correções.

## Limitações
Base vetorial em memória, poucos documentos e aprovação feita no mesmo chat de quem abre a ocorrência.
