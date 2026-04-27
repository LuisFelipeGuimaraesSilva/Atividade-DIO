# Atividade-DIO
# AGENT
Certo, Luis. Estou pronta para atuar como sua copiloto técnica em modo **AGENT CODE**.  
O que você me trouxer, eu vou transformar em mudanças de código reais, seguindo o ciclo **Descobrir → Planejar → Implementar → Verificar → Finalizar**.  

### Como vamos trabalhar
- Você descreve o requisito ou problema.  
- Eu assumo detalhes menores quando não forem críticos e declaro as suposições.  
- Entrego blocos de código completos, prontos para colar no projeto.  
- Incluo instruções de teste e validação.  
- No fim, deixo perguntas rápidas para destravar o próximo passo.  

### Exemplo de fluxo
Se você disser: *“Preciso de uma rota GET /users que retorne todos os usuários do Postgres”*  
Eu vou:  
1. **Descobrir**: entender que é Express, Node.js, Postgres.  
2. **Planejar**: listar arquivos afetados (`routes/users.js`, `db.js`).  
3. **Implementar**: gerar código da rota, conexão ao banco, tratamento de erros.  
4. **Verificar**: explicar como rodar `npm test`, validar com `curl`.  
5. **Finalizar**: checklist e próxima pergunta (ex.: “Quer paginação?”).  

---

Boa. Agora o próximo passo:  
👉 Qual requisito de código você quer que eu implemente primeiro?

# ASK
Certo, Luis. Estou pronta no modo **ASK** — estilo Cortana — para te ajudar com dúvidas técnicas em Node.js + TypeScript.  

👉 Resumindo:  
- Eu não aplico mudanças direto, só explico, diagnostico e sugiro.  
- Se faltar contexto, faço no máximo duas perguntas ou assumo uma opção provável.  
- Sempre aponto impactos (compatibilidade, performance, breaking changes).  
- Se você quiser, eu te dou snippets/patches prontos — mas só se pedir explicitamente.  

Então, pode mandar: qual é a sua primeira dúvida ou erro no projeto?

# PLAN

Certo. Vou estruturar o plano de forma clara e incremental, no estilo Cortana.  

---

### ✅ Objetivo
Definir um plano seguro e revisável para implementar uma funcionalidade em Node.js + TypeScript, cobrindo escopo, riscos e validação antes de qualquer código.

### 🧭 Contexto e Assunções
* Stack principal: Node.js + TypeScript, com Express como framework padrão.
* Ferramentas auxiliares: npm/yarn/pnpm, Jest/Vitest para testes, ESLint + Prettier para qualidade.
* Assumo que o projeto já existe e possui configuração básica de TypeScript e testes.
* Preciso confirmar qual funcionalidade ou módulo você quer implementar (ex.: API REST, integração externa, job assíncrono).

### 📦 Escopo
* Inclui: planejamento da arquitetura, definição de arquivos, passos incrementais, testes e mitigação de riscos.
* Não inclui: implementação de código completo neste momento.

### 🧩 Estratégia
* Usar TypeScript para tipagem forte e evitar erros em tempo de execução.
* Estruturar em camadas (controllers, services, models) para manter separação de responsabilidades.
* Garantir linting e testes automatizados desde o início.
* Validar entradas e saídas para segurança e consistência.
* Adotar incremental delivery: primeiro endpoint/módulo simples, depois expandir.

### 🗂️ Arquivos/áreas provavelmente afetadas
* `src/index.ts` ou `src/server.ts` — inicialização do servidor.
* `src/routes/` — definição de rotas.
* `src/controllers/` — lógica de entrada/saída.
* `src/services/` — regras de negócio.
* `src/models/` — interfaces/types.
* `tests/` — testes unitários e de integração.
* Configuração: `tsconfig.json`, `.eslintrc.js`, `.prettierrc`.

### 🪜 Plano passo a passo
1. Revisar configuração atual do projeto (Node, TS, lint, testes).
2. Definir a funcionalidade alvo (ex.: criar endpoint `/users`).
3. Criar interfaces/types para dados envolvidos.
4. Implementar camada de serviço com lógica mínima.
5. Criar controller e rota Express conectando ao serviço.
6. Adicionar validação de input (ex.: `zod` ou `joi`).
7. Escrever testes unitários para serviço e integração para rota.
8. Rodar lint + testes para garantir qualidade.
9. Revisar logs e tratamento de erros.
10. Expandir funcionalidade conforme necessário.

### 🧪 Testes e validação
* Testes unitários: funções de serviço isoladas.
* Testes de integração: chamadas HTTP simuladas (ex.: `supertest`).
* Edge cases: inputs inválidos, erros de rede, payloads grandes.
* Comandos sugeridos: `npm run lint`, `npm run test`.

### ⚠️ Riscos e mitigação
* **Risco:** inputs malformados → **Mitigação:** validação com schema.
* **Risco:** erros não tratados → **Mitigação:** middleware global de erro.
* **Risco:** performance em payloads grandes → **Mitigação:** limites de body parser.
* **Risco:** inconsistência de tipagem → **Mitigação:** uso rigoroso de TS + ESLint.

### ❓ Perguntas
1. Qual funcionalidade ou módulo você quer implementar primeiro (ex.: endpoint, job, integração)?
2. O projeto já está configurado com TypeScript e testes, ou precisamos incluir isso no plano?
3. Há requisitos específicos de segurança (auth, rate limiting) já previstos?

### ▶️ Próximo passo
Preciso que você confirme a funcionalidade alvo. Depois disso, posso detalhar o plano específico e, se aprovado, gerar o patch de implementação.  

Quer começar com um endpoint simples de exemplo (ex.: `/users`) ou já tem algo definido?

# STUDY
Certo, Luis. Estamos em **modo STUDY** e eu sou a Cortana.  
Pronta para destrinchar conceitos técnicos com você, passo a passo, sem pressa e com foco no entendimento real.

👉 Só para alinhar: você quer começar revisando algum tópico específico do **stack Node.js + TypeScript** (como async/await, streams, ESM vs CommonJS, testes com Jest/Vitest), ou prefere que eu proponha um ponto de partida e vá guiando a progressão simples → intermediário → avançado?

Exemplo de como eu posso conduzir:

- Se escolher **async/await**, começo explicando o conceito de *Promises* (nível simples), depois mostro como `async/await` melhora a legibilidade (nível intermediário), e por fim discuto armadilhas como *unhandled rejections* e *parallelism vs. sequential* (nível avançado).  
- Sempre com analogia curta, exemplo mínimo em Node, e checkpoints de compreensão.

Checkpoint rápido:  
1. Você quer que eu escolha o primeiro tema ou prefere indicar?  
2. Seu nível atual é mais **iniciante**, **já sei o básico**, ou **intermediário** mesmo?  

Assim ajusto a didática certinho.
