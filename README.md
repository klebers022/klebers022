<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:0D1117,55:161B22,100:00D9FF&text=Kleber%20da%20Silva&fontColor=ffffff&fontSize=46&fontAlignY=36&desc=Full%20Stack%20%E2%80%A2%20Sistemas%20Distribu%C3%ADdos%20%E2%80%A2%20Cloud%20%26%20DevOps&descAlignY=58&descSize=16&animation=fadeIn"/>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=18&duration=2800&pause=900&color=00D9FF&center=true&vCenter=true&width=640&lines=Construo+sistemas+que+n%C3%A3o+perdem+dados.;10.000+eventos+sob+caos.+0+perdidos.;Help+desk+multiempresa+com+IA+que+resolve+antes+do+chamado.;Outbox+%E2%80%A2+RabbitMQ+%E2%80%A2+Kubernetes+%E2%80%A2+GitOps;React+%E2%80%A2+TypeScript+%E2%80%A2+Node.js+%E2%80%A2+PostgreSQL;Da+arquitetura+ao+deploy+em+produ%C3%A7%C3%A3o." />

<p>
<a href="https://www.linkedin.com/in/kleberdasilva-/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:klebersduarte@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="#-hookline--webhooks-que-não-se-perdem"><img src="https://img.shields.io/badge/🪝_Hookline-ver_projeto-00D9FF?style=for-the-badge&labelColor=0D1117"/></a>
<a href="#-nexadesk--help-desk-multiempresa-com-ia"><img src="https://img.shields.io/badge/🎫_NexaDesk-ver_projeto-A371F7?style=for-the-badge&labelColor=0D1117"/></a>
</p>

<img src="https://img.shields.io/badge/📍_São_Paulo,_Brasil-161B22?style=flat-square"/>
<img src="https://img.shields.io/badge/🎓_ADS_@_FIAP-161B22?style=flat-square"/>
<img src="https://img.shields.io/badge/💼_Aberto_a_oportunidades-00D9FF?style=flat-square&labelColor=0D1117"/>

</div>

<br/>

## 👨‍💻 `whoami`

```ts
const kleber = {
  papel: "Desenvolvedor Full Stack",
  base: "São Paulo, BR · ADS @ FIAP",
  stack: ["React", "TypeScript", "Node.js", "PostgreSQL", "Docker", "Kubernetes"],
  curte: ["mensageria", "confiabilidade", "CI/CD", "o que acontece depois do git push"],
  agora: "garantindo que nenhum webhook se perca 🪝",
  regra: "se não foi testado sob falha, não está pronto",
};
```

Gosto de participar do ciclo inteiro: a ideia, a arquitetura, o backend e o frontend, os testes, o container, o pipeline e a aplicação rodando. Cada projeto meu precisa resolver um problema concreto e ir além de um CRUD. Hoje estou indo mais fundo em **sistemas distribuídos, Cloud, DevOps e IA aplicada a produtos**.

<br/>

## ⭐ Projetos em destaque

<table>
<tr>
<th width="50%">🪝 <a href="#-hookline--webhooks-que-não-se-perdem">Hookline</a></th>
<th width="50%">🎫 <a href="#-nexadesk--help-desk-multiempresa-com-ia">NexaDesk</a></th>
</tr>
<tr>
<td valign="top"><b>O problema:</b> entregar webhooks sem perder nenhum, mesmo com tudo caindo.</td>
<td valign="top"><b>O problema:</b> um help desk para várias empresas no mesmo sistema, sem que uma veja os dados da outra.</td>
</tr>
<tr>
<td valign="top"><b>O difícil:</b> mensageria, retries, idempotência, Kubernetes e GitOps.</td>
<td valign="top"><b>O difícil:</b> multi-tenant, RBAC, IA com fallback e deploy automatizado.</td>
</tr>
<tr>
<td valign="top"><b>A prova:</b> 10.000 eventos sob caos, 0 perdidos.</td>
<td valign="top"><b>A prova:</b> 53 endpoints, 4 perfis de acesso, CI/CD até a Azure.</td>
</tr>
</table>

<br/>

## 🪝 Hookline — webhooks que não se perdem

<div align="center">

<a href="https://github.com/klebers022/hookline"><img width="100%" src="./assets/hookline-flow.svg" alt="Animação do caminho de um evento no Hookline: Cliente, API, PostgreSQL, RabbitMQ, Carteiro e Endpoint, com retry e DLQ"/></a>

### Entrega confiável de webhooks: publique uma vez, chegue sempre

<sub>O cliente publica um evento uma vez. O Hookline entrega a cada endpoint inscrito pelo menos uma vez, ou move para uma dead-letter queue, e guarda o registro de cada tentativa.</sub>

<br/><br/>

<img src="https://img.shields.io/badge/eventos_sob_caos-10.000-00D9FF?style=flat-square&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/eventos_perdidos-0-3FB950?style=flat-square&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/ingestão-~415_ev%2Fs_por_processo-00D9FF?style=flat-square&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/retries-6_em_~8h36-FFB224?style=flat-square&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/ADRs-15-00D9FF?style=flat-square&labelColor=0D1117"/>

</div>

> [!IMPORTANT]
> **Provado, não prometido.** O `pnpm chaos` publica 10 mil eventos enquanto derruba o carteiro, o relay, o RabbitMQ, um pod da API e o Postgres. Depois confere cada evento: todos estão no banco exatamente uma vez e cada entrega terminou. No caminho, o teste achou **3 bugs reais**, cada um corrigido no seu próprio PR e um deles com [postmortem](https://github.com/klebers022/hookline/tree/main/docs/postmortems).

<table>
<tr>
<td width="50%" valign="top">

#### 🔁 Confiabilidade

- **Outbox transacional**: evento, entregas e outbox numa única transação
- **Retries sem temporizadores**, com filas quorum do RabbitMQ e TTL
- **Circuit breaker** e limite de envio por endpoint, para um cliente com problema não atrasar os outros
- **Idempotência** na publicação e `webhook-id` estável para o destino deduplicar
- **Encerramento gracioso** sem repetir tentativa já registrada

</td>
<td width="50%" valign="top">

#### 🛡️ Segurança e operação

- **Standard Webhooks**: assinatura com rotação de segredo sem downtime
- **Anti-SSRF** que fixa o IP validado (sem DNS rebinding)
- **k3s + Kustomize + Argo CD**: GitOps sincronizando da `main`
- **Pod Security `restricted`**, NetworkPolicies e imagens varridas pelo Trivy
- **Prometheus, Grafana e OpenTelemetry**: um trace atravessa a fila, e cada alerta tem runbook
- **Backup diário** do Postgres com a restauração testada no CI

</td>
</tr>
</table>

<details>
<summary><b>📊 Resultado do teste de caos</b></summary>
<br/>

| Destino  | Comportamento                      | Entregas | Entregues | Mortas (DLQ) |
| -------- | ---------------------------------- | -------: | --------: | -----------: |
| `flaky`  | falha 10% das vezes                |    9.632 |     9.632 |            0 |
| `outage` | fora do ar nos 2 primeiros minutos |    9.632 |     9.632 |            0 |
| `broken` | sempre falha                       |       96 |         0 |           96 |

<sub>Os bugs encontrados: entregas presas atrás de um circuito aberto, a API caindo quando o Postgres reiniciava e uma liveness probe que matava o Postgres no meio da recuperação.</sub>

</details>

<details>
<summary><b>🖥️ Painel: cada tentativa de uma entrega</b></summary>
<br/>

<img src="https://raw.githubusercontent.com/klebers022/hookline/main/docs/images/dashboard.png" alt="Painel do Hookline mostrando uma entrega que falhou duas vezes e depois deu certo"/>

</details>

<div align="center">

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white"/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/>
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white"/>
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white"/>

<br/><br/>

<a href="https://github.com/klebers022/hookline"><img src="https://img.shields.io/badge/Repositório-Hookline-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
<a href="https://github.com/klebers022/hookline/blob/main/docs/architecture.md"><img src="https://img.shields.io/badge/Arquitetura-ler-0D1117?style=for-the-badge&logo=readthedocs&logoColor=00D9FF"/></a>
<a href="https://github.com/klebers022/hookline/blob/main/docs/chaos.md"><img src="https://img.shields.io/badge/Teste_de_caos-ver_prova-0D1117?style=for-the-badge&logo=testinglibrary&logoColor=00D9FF"/></a>
<a href="https://github.com/klebers022/hookline/tree/main/docs/adr"><img src="https://img.shields.io/badge/15_ADRs-decisões-0D1117?style=for-the-badge&logo=bookstack&logoColor=00D9FF"/></a>

</div>

<br/>

## 🎫 NexaDesk — help desk multiempresa com IA

<div align="center">

<a href="https://github.com/klebers022/ApiNexaDesk"><img width="100%" src="./assets/nexadesk-flow.svg" alt="Animação do NexaDesk: o solicitante descreve o problema, o assistente de IA classifica e o pedido é resolvido por um artigo ou vira chamado na fila do analista"/></a>

### A IA resolve antes de virar chamado

<sub>Uma plataforma SaaS de chamados para várias empresas: cada uma com seus usuários, equipes, categorias, base de conhecimento e dados isolados. Fiz a modelagem, a API, o frontend, os testes, o container e o pipeline até a VM na Azure.</sub>

<br/><br/>

<img src="https://img.shields.io/badge/endpoints_REST-53-A371F7?style=flat-square&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/domínios-13-A371F7?style=flat-square&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/RBAC-4_perfis-A371F7?style=flat-square&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/multi--tenant-company__id_em_toda_query-A371F7?style=flat-square&labelColor=0D1117"/>
<img src="https://img.shields.io/badge/IA-Gemini_%2B_fallback-3FB950?style=flat-square&labelColor=0D1117"/>

</div>

> [!TIP]
> **IA que nunca deixa o usuário sem resposta.** O assistente classifica o pedido (categoria, prioridade, título e confiança) e busca soluções nos artigos publicados da própria empresa. O solicitante pode resolver ali mesmo, sem abrir chamado. Se precisar, o chamado e o registro da interação são criados **na mesma transação**. Sem chave do Gemini ou se o modelo falhar, uma heurística assume a triagem.

<table>
<tr>
<td width="33%" valign="top">

#### 🧠 IA aplicada

- Triagem com **Gemini 2.5 Flash** e saída JSON validada
- **Fallback heurístico** por urgência, impacto e tema
- Busca na **base de conhecimento** do tenant
- **Auditoria** de cada interação com IA

</td>
<td width="33%" valign="top">

#### 🏢 Multiempresa e segurança

- **Isolamento por `company_id`** em todas as queries
- **RBAC**: `SUPER_ADMIN`, `COMPANY_ADMIN`, `ANALYST`, `REQUESTER`
- **JWT** que confere o usuário no banco a cada requisição
- **Zod**, SQL parametrizado, Helmet, CORS e rate limit

</td>
<td width="33%" valign="top">

#### 🚢 Entrega

- **Docker multi-stage** com usuário não-root
- **GitHub Actions**: typecheck, testes e build
- **Deploy automático via SSH** após o CI na `main`
- **VM Linux na Azure** atrás de **Nginx** com HTTPS (Certbot)

</td>
</tr>
</table>

<details>
<summary><b>🔐 O caminho de uma requisição e do deploy</b></summary>
<br/>

```text
Request → rate limit → JWT (usuário conferido no banco) → RBAC → Zod
        → service com regra de negócio → SQL parametrizado filtrado por company_id → JSON
```

```mermaid
flowchart LR
  dev([git push main]) --> ci[CI: typecheck · test · docker build]
  ci -->|sucesso| ssh[Deploy via SSH]
  ssh --> vm[VM Linux na Azure]
  user([Usuário]) -->|HTTPS| nginx[Nginx + Certbot]
  vm -.-> nginx
  nginx -->|127.0.0.1:3000| api[Container da API]
  api --> db[(PostgreSQL / Supabase)]
  api -.->|opcional| gemini[Gemini]
```

<sub>No frontend: React + TypeScript + Vite, React Router com guards por perfil, TanStack Query, React Hook Form + Zod, Tailwind e dashboards em Recharts. São 14 rotas consumindo 42 operações da API.</sub>

</details>

<div align="center">

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Express_5-000000?style=flat-square&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/>
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white"/>
<img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/>
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
<img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white"/>

<br/><br/>

<a href="https://github.com/klebers022/ApiNexaDesk"><img src="https://img.shields.io/badge/Repositório-API-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
<a href="https://github.com/klebers022/NexaDesk"><img src="https://img.shields.io/badge/Repositório-Frontend-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
<a href="https://github.com/klebers022/ApiNexaDesk/blob/main/docs/architecture.md"><img src="https://img.shields.io/badge/Arquitetura-ler-0D1117?style=for-the-badge&logo=readthedocs&logoColor=A371F7"/></a>
<a href="https://github.com/klebers022/ApiNexaDesk/blob/main/docs/ai-assistant.md"><img src="https://img.shields.io/badge/Assistente_IA-como_funciona-0D1117?style=for-the-badge&logo=googlegemini&logoColor=A371F7"/></a>

</div>

<br/>

## 🛠️ Caixa de ferramentas

<table>
<tr>
<td width="150"><b>Frontend</b></td>
<td>
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
</td>
</tr>
<tr>
<td><b>Backend & Dados</b></td>
<td>
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white"/>
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white"/>
<img src="https://img.shields.io/badge/APIs_REST-0D1117?style=for-the-badge&logo=swagger&logoColor=00D9FF"/>
</td>
</tr>
<tr>
<td><b>Qualidade</b></td>
<td>
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white"/>
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white"/>
<img src="https://img.shields.io/badge/Testes_de_caos-0D1117?style=for-the-badge&logo=testinglibrary&logoColor=00D9FF"/>
<img src="https://img.shields.io/badge/Testes_de_carga-0D1117?style=for-the-badge&logo=k6&logoColor=00D9FF"/>
</td>
</tr>
<tr>
<td><b>DevOps & Cloud</b></td>
<td>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white"/>
<img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
</td>
</tr>
<tr>
<td><b>Observabilidade</b></td>
<td>
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white"/>
</td>
</tr>
<tr>
<td><b>Ferramentas</b></td>
<td>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/Power_Automate-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white"/>
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
</td>
</tr>
</table>

<br/>

## 📂 Outros projetos

<table>
<tr>
<td width="33%" valign="top">

**✉️ [SmartEmail](https://github.com/klebers022/smartemail)**

<sub>Criação e envio de e-mails com conteúdo gerado por IA, automação de disparos e histórico.</sub>

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Power_Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white"/>

</td>
<td width="33%" valign="top">

**🤖 [Hackathon CAPES](https://github.com/Giovani-SantAna-Pedroso/Hackathon_CAPES)**

<sub>Chatbot com IA para melhorar a busca e a pesquisa no portal de periódicos da CAPES.</sub>

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/IA-0D1117?style=flat-square&logoColor=00D9FF"/>

</td>
<td width="33%" valign="top">

**🌧️ [FloodAlert](https://github.com/klebers022/FloodAlert)**

<sub>Monitoramento de enchentes com alertas, dados meteorológicos e rotas mais seguras.</sub>

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>

</td>
</tr>
<tr>
<td width="33%" valign="top">

**🚗 [HelpCar](https://github.com/klebers022/helpcarnext)**

<sub>Projeto com a <b>Porto Seguro</b>: IA para identificar problemas mecânicos a partir dos alertas do veículo.</sub>

<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/IA-0D1117?style=flat-square&logoColor=00D9FF"/>

</td>
<td width="33%" valign="top">

**🐾 [AdoteJá](https://github.com/klebers022/AdoteJa)**

<sub>Conecta animais disponíveis para adoção a possíveis adotantes.</sub>

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white"/>

</td>
<td width="33%" valign="top">

**📱 [Motix](https://github.com/klebers022/motix-app)**

<sub>Aplicativo mobile para gerenciamento e organização de pátios.</sub>

<img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white"/>

</td>
</tr>
</table>

<br/>

## 📊 Atividade

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=klebers022&show_icons=true&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=00D9FF&icon_color=00D9FF&rank_icon=github"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=klebers022&layout=compact&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=00D9FF&langs_count=6"/>

<img height="170" src="https://streak-stats.demolab.com?user=klebers022&theme=github-dark-blue&hide_border=true&background=0D1117&ring=00D9FF&fire=00D9FF&currStreakLabel=00D9FF"/>

</div>

<br/>

## 🤝 Contato

<div align="center">

Aberto a oportunidades e a boas conversas sobre sistemas distribuídos, arquitetura, cloud e automação.

<br/>

<a href="https://www.linkedin.com/in/kleberdasilva-/"><img src="https://img.shields.io/badge/LinkedIn-Kleber%20da%20Silva-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:klebersduarte@gmail.com"><img src="https://img.shields.io/badge/Email-klebersduarte%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=klebers022&style=flat-square&color=00D9FF&label=Profile+Views"/>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:0D1117,50:161B22,100:00D9FF"/>
