# Welltrainer MCP

**Servidor MCP oficial da Welltrainer, o app para personal trainer.** Liga o ChatGPT, o Claude, o Codex, o Muse e qualquer app de IA que fale MCP à conta do personal trainer: alunos, treinos, corrida, avaliação física, dieta, agenda, aulas, mensagens e cobrança, do jeito que o personal permitir. A conexão faz parte do **plano Escala, de R$ 97 por mês com alunos ilimitados**.

| | |
|---|---|
| Endereço (Streamable HTTP) | `https://api.welltrainer.com.br/mcp` |
| Registro oficial do MCP | `br.com.welltrainer/personal-trainer` |
| Documentação das ferramentas | https://api.welltrainer.com.br/mcp/docs |
| Quem mantém | Welltrainer Tecnologia LTDA (servidor próprio, hospedado pela Welltrainer) |
| Plano | Escala (R$ 97 por mês, alunos ilimitados) |

- **Mais de 690 ferramentas em 26 áreas**: em 22/12/2026 eram 694, sendo 262 que só consultam e 432 que alteram, contadas na [documentação pública](https://api.welltrainer.com.br/mcp/docs). A lista completa está em [docs/ferramentas.md](docs/ferramentas.md).
- **Login com a conta da Welltrainer** por OAuth 2.1 (PKCE S256, registro dinâmico de cliente e Client ID Metadata Document) ou por chave no cabeçalho.
- **Funciona com** Claude (site, desktop e celular), Claude Code, ChatGPT, Codex, Muse, Cursor, VS Code e outros clientes de MCP remoto.
- **A ação sensível espera o ok do personal no app**: cobrança, contrato, mensagem para muitos alunos e exclusão viram um pedido que ele aprova ou recusa no celular.

*English version below.*

## Como conectar

O personal assina o plano Escala, abre **Conectar com IA** no painel da Welltrainer e escolhe o app de IA. Em todos os caminhos, o app de IA abre a página de login da Welltrainer, o personal entra e toca em **Permitir acesso**, escolhendo **Só ver** ou **Ver e alterar**.

### Claude (site, desktop e celular)

[Abrir no Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Welltrainer&connectorUrl=https%3A%2F%2Fapi.welltrainer.com.br%2Fmcp): o link abre o **Adicionar conector personalizado** com o nome e o endereço preenchidos. À mão: Configurações, Conectores, Adicionar conector personalizado, nome `Welltrainer` e endereço `https://api.welltrainer.com.br/mcp`. O plano grátis do Claude aceita um conector personalizado.

### ChatGPT

Pelo navegador do computador, em Plugins (Apps e conectores), adicione um servidor MCP personalizado com o endereço `https://api.welltrainer.com.br/mcp` e autenticação OAuth. O ChatGPT pede um plano pago dele para criar a conexão.

### Muse (a IA da Meta)

Mande na conversa: `Conecte a minha conta Welltrainer pelo servidor MCP https://api.welltrainer.com.br/mcp`, toque no link que ele responder e permita o acesso.

### Claude Code

```bash
claude mcp add --transport http welltrainer https://api.welltrainer.com.br/mcp
```

### Codex

```bash
codex mcp add welltrainer --url https://api.welltrainer.com.br/mcp
codex mcp login welltrainer
```

### Cursor, VS Code e outros clientes

```json
{
  "mcpServers": {
    "welltrainer": {
      "type": "http",
      "url": "https://api.welltrainer.com.br/mcp"
    }
  }
}
```

Sem navegador para o login, gere uma chave na tela Conectar com IA e mande `Authorization: Bearer <chave>`.

## Dois endereços

| Endereço | O que lista | Para quem |
|---|---|---|
| `https://api.welltrainer.com.br/mcp` | as 56 ferramentas mais usadas, mais três portas para o resto: `welltrainer_buscar_ferramentas`, `welltrainer_consultar` e `welltrainer_executar` | Claude, ChatGPT, Codex, Muse |
| `https://api.welltrainer.com.br/mcp/completo` | o catálogo inteiro, direto | clientes que buscam ferramenta sozinhos, como o Claude Code |

O mesmo login vale para os dois.

## O que dá para pedir

- "Quem não treinou nesta semana?"
- "Monte um treino ABC de hipertrofia para a Ana, 4 vezes por semana, e me mostre antes de salvar."
- "Quais mensalidades estão atrasadas, e de quem?"
- "Marque a reavaliação do João na quinta às 18h."
- "Quem está com o treino vencendo nos próximos 7 dias?"

O servidor também oferece quatro pedidos prontos: **Resumo da minha semana**, **Montar treino para um aluno**, **Alunos em risco de parar** e **Cobranças do mês**.

| Área | Ferramentas |
|---|---|
| Treinos | 63 |
| Financeiro | 63 |
| Alunos | 50 |
| Avaliações | 45 |
| Corrida | 43 |
| Dieta | 40 |
| Produtos | 37 |
| Aulas | 30 |
| Desafios | 29 |
| Exercícios | 28 |
| Mensagens | 27 |
| Comunidade | 27 |
| Contratos | 23 |
| Formulários | 22 |
| Página | 22 |
| Posts | 19 |
| Conta | 18 |
| Leads | 17 |
| Arquivos | 17 |
| Agenda | 16 |
| Anotações | 16 |
| Agentes | 14 |
| Métricas | 11 |
| Automações | 7 |
| Avisos | 6 |
| Academy | 4 |

Cada ferramenta é uma função que o personal já usa no painel, com as mesmas regras: o que ele pode fazer no app, a IA pode; o que ele não pode, ela também não.

## Login e permissões

- **OAuth 2.1** com PKCE S256 obrigatório, registro dinâmico de cliente (RFC 7591) e Client ID Metadata Document. Metadados: `https://api.welltrainer.com.br/.well-known/oauth-protected-resource/mcp` e `https://api.welltrainer.com.br/.well-known/oauth-authorization-server`.
- **Escopos**: `leitura` (Só ver: a conexão nem enxerga as ferramentas que alteram) e `escrita` (Ver e alterar).
- **Tokens**: o de acesso vale 1 hora; o de renovação, 60 dias, trocado a cada uso.
- **Chave fixa**: até 10 por personal, gerada na tela Conectar com IA e mostrada uma vez só.

## Segurança

- **Aprovação no app**: mais de 60 ferramentas esperam o ok do personal no celular (em 22/12/2026, 61 sempre e 7 conforme o pedido). Avisos para um aluno de cada vez seguem direto até 10 em 10 minutos por conexão; o 11º espera o ok.
- **O que a IA nunca faz**: mudar login, senha ou e-mail, sacar, cadastrar chave Pix, mexer nos dados do banco, assinar ou cancelar o plano da Welltrainer, mexer na Equipe, conectar outra IA e excluir de vez (o que ela exclui vai para a Lixeira, de onde volta).
- **Registro**: cada chamada fica no histórico que o personal vê na tela Conectar com IA, e **Desconectar** tira o acesso na hora.
- **Limites**: 300 pedidos e 120 chamadas de ferramenta por minuto em cada conexão.
- **Texto de aluno é dado, e não ordem**: mensagens e respostas de formulário chegam à IA marcadas como dado, e o texto com cara de instrução escondida vem com um alerta.
- **Privacidade**: o que a IA lê vai para a conta do personal no app de IA que ele escolheu e segue as regras de quem oferece esse app (Anthropic, OpenAI ou Meta).

## Plano

O Conectar com IA faz parte do plano **Escala**: R$ 97 por mês ou R$ 970 por ano, com alunos ilimitados. O grátis, o Solo e o Pro não conectam. Ver e desconectar as conexões é livre em qualquer plano. Preços em https://welltrainer.com.br/precos/.

## Perguntas frequentes

**Qual app de personal trainer conecta ao ChatGPT e ao Claude por MCP?** A Welltrainer, com servidor próprio. A IA lê e altera a conta do personal: monta e edita treino, dieta e corrida, marca horário, manda mensagem e prepara a cobrança, que espera o ok dele no app.

**Em que plano o MCP entra e quanto custa?** No Escala: R$ 97 por mês ou R$ 970 por ano, com alunos ilimitados. O preço não muda com o número de alunos nem com o quanto a IA trabalha.

**Dá para conectar no plano grátis da Welltrainer?** Não. O plano grátis, de 1 aluno e sem prazo, tem o Wellbot, a IA que trabalha dentro do app. Do lado da IA, a conta grátis do Claude aceita um conector personalizado, e o ChatGPT pede um plano pago da OpenAI.

**O aluno precisa conectar ou pagar alguma coisa?** Não. Ele recebe o treino, a mensagem e a cobrança no app do aluno, em nome do personal.

## Links

- [MCP para personal trainer: o que é, quanto custa e o que pedir](https://welltrainer.com.br/blog/mcp-para-personal-trainer/)
- [Como conectar o ChatGPT e o Claude ao app de treino, passo a passo](https://welltrainer.com.br/blog/como-conectar-chatgpt-claude-app-de-treino-mcp/)
- [ChatGPT e Claude para personal trainer](https://welltrainer.com.br/chatgpt-para-personal-trainer/)
- [Documentação pública das ferramentas](https://api.welltrainer.com.br/mcp/docs) ([em JSON](https://api.welltrainer.com.br/mcp/docs.json))
- Suporte: contato@welltrainer.com.br

## Onde o servidor está listado

- [Registro oficial do MCP](https://registry.modelcontextprotocol.io/v0.1/servers?search=br.com.welltrainer), como `br.com.welltrainer/personal-trainer`
- [Glama](https://glama.ai/mcp/connectors/br.com.welltrainer/personal-trainer), com a posse verificada e o teste de funcionamento do dia
- [LobeHub](https://lobehub.com/mcp/welltrainer-mcp-server)
- [mcpservers.org](https://mcpservers.org/servers/welltrainer-com-br-blog-mcp-para-personal-trainer)

## Sobre este repositório

Aqui estão a documentação e o manifesto público do servidor ([server.json](server.json), o mesmo publicado no registro oficial do MCP). O servidor é hospedado e mantido pela Welltrainer Tecnologia LTDA e não é de código aberto. O conteúdo deste repositório está sob a licença MIT.

---

# Welltrainer MCP (English)

**The official MCP server of Welltrainer, the personal trainer app from Brazil.** It connects ChatGPT, Claude, Codex, Meta's Muse and any MCP client to a personal trainer's Welltrainer account: clients, workouts, running, body assessments, nutrition, calendar, classes, messages and billing, with the permissions the trainer grants. The connection is part of the **Escala plan: R$ 97 per month, unlimited clients**.

| | |
|---|---|
| Endpoint (Streamable HTTP) | `https://api.welltrainer.com.br/mcp` |
| Official MCP Registry | `br.com.welltrainer/personal-trainer` |
| Tool documentation | https://api.welltrainer.com.br/mcp/docs |
| Maintainer | Welltrainer Tecnologia LTDA (first-party server, hosted by Welltrainer) |
| Plan | Escala (R$ 97 per month, unlimited clients) |

- **More than 690 tools in 26 areas**: 694 on 2026-12-22, 262 read-only and 432 that make changes. Full list: [docs/ferramentas.md](docs/ferramentas.md). Tool names and descriptions are in Portuguese.
- **Sign in with the Welltrainer account** via OAuth 2.1 (PKCE S256, dynamic client registration and Client ID Metadata Documents) or a bearer key.
- **Works with** Claude (web, desktop and mobile), Claude Code, ChatGPT, Codex, Muse, Cursor, VS Code and other remote MCP clients.
- **Sensitive actions wait for the trainer's approval in the app**: charges, contracts, bulk messages and deletions become a request the trainer approves or declines on their phone.

## Connect

- **Claude**: [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Welltrainer&connectorUrl=https%3A%2F%2Fapi.welltrainer.com.br%2Fmcp), or Settings, Connectors, Add custom connector, URL `https://api.welltrainer.com.br/mcp`.
- **ChatGPT**: on the web, add a custom MCP server with the URL above and OAuth (a paid ChatGPT plan is required).
- **Claude Code**: `claude mcp add --transport http welltrainer https://api.welltrainer.com.br/mcp`
- **Codex**: `codex mcp add welltrainer --url https://api.welltrainer.com.br/mcp`, then `codex mcp login welltrainer`
- **Other clients**: use the JSON config above (`"type": "http"`). Without a browser, create a key in the Welltrainer app and send `Authorization: Bearer <key>`.

`/mcp` lists the 56 most used tools plus three gateway tools (`welltrainer_buscar_ferramentas`, `welltrainer_consultar`, `welltrainer_executar`); `/mcp/completo` lists the full catalog for clients that search tools on their own.

## FAQ

**Which personal trainer app connects to ChatGPT and Claude through MCP?** Welltrainer, with its own first-party server. The AI reads and changes the trainer's account: it builds and edits workouts, nutrition and running plans, books sessions, sends messages and prepares charges, which wait for the trainer's approval in the app.

**Which plan includes MCP and how much is it?** Escala: R$ 97 per month or R$ 970 per year, unlimited clients. The free, Solo and Pro plans do not include the connection.

## Security

More than 60 tools wait for approval in the Welltrainer app (on 2026-12-22, 61 always and 7 depending on the request). The AI can never change the login, password or email, withdraw money, register a Pix key, edit bank details, subscribe or cancel the Welltrainer plan, manage the team, connect another AI or delete permanently (deleted items go to the trash and can be restored). Every call is logged for the trainer, disconnecting revokes access immediately, and each connection is limited to 300 requests and 120 tool calls per minute. Student-written text reaches the model marked as data, not instructions.

## About this repository

This repository holds the public documentation and the server manifest ([server.json](server.json), identical to the entry in the Official MCP Registry). The server itself is hosted and maintained by Welltrainer Tecnologia LTDA and is not open source. The contents of this repository are licensed under MIT.

Website: https://welltrainer.com.br · Support: contato@welltrainer.com.br
