# NetWise

**App Android de revisão espaçada em áudio sobre redes e tecnologia.**
Cards curtos de áudio (1 a 3 minutos) num feed vertical, com perguntas de lembrança e um agendador que decide quando cada conceito deve voltar.

> **Sobre este repositório.** É uma **vitrine**: explica o que o NetWise faz, como foi desenhado e como foi construído. O código-fonte é privado, porque o produto será lançado comercialmente.

![Flutter](https://img.shields.io/badge/Flutter-app-02569B?logo=flutter&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-AWS-844FBA?logo=terraform&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

## O problema

Quem estuda redes e tecnologia lê muito e esquece rápido. Ler de novo não resolve; lembrar ativamente e rever **no momento certo** resolve. O NetWise junta três ideias:

- **Conteúdo em áudio**, para estudar no trajeto, com a tela bloqueada ou de fone.
- **Lembrança ativa**: cada card termina com uma pergunta, e a resposta (Errei, Difícil, Bom, Fácil) alimenta o agendador.
- **Repetição espaçada com FSRS**, o algoritmo que estima a chance de esquecimento de cada conceito.

## O que o app faz

- Feed vertical com áudio automático, estilo Reels.
- Pergunta de lembrança e avaliação em quatro níveis.
- **Progressão adaptativa:** conceitos organizados em escadas de 5 níveis; a dificuldade é escolhida para manter o acerto perto de 75%, e o aluno só sobe de nível depois de passar pelos anteriores.
- **Modo trajeto**, só áudio.
- **Offline primeiro:** tudo funciona sem internet e sincroniza depois.
- Progresso visual da "sua rede" e notificação diária.

## Como é construído

```mermaid
flowchart LR
  subgraph Clientes
    APP[App Flutter offline-first]
    ADM[Painel de curadoria]
  end
  APP -- sincronização --> API[API sem estado]
  ADM --> API
  APP -- áudio --> CDN[CDN + armazenamento]
  API --> DB[(PostgreSQL)]
  DB -- fila de tarefas --> W[Workers do pipeline de conteúdo]
  W -- IA --> W
  W -- publica --> CDN
```

| Camada | Tecnologia |
|---|---|
| App | Flutter (Android, iOS, PWA), Riverpod, banco local SQLite |
| API | FastAPI em contêiner, sem estado |
| Dados | PostgreSQL gerenciado |
| Arquivos | Armazenamento de objetos com CDN |
| Pipeline de conteúdo | Fila no banco e workers na mesma imagem da API |
| IA | Claude e Gemini, em etapas separadas de geração e verificação |
| Infraestrutura | Terraform, CI no GitHub Actions |

## Decisões de engenharia que valem destaque

- **Domínio puro e testado.** As regras de estudo (agendamento, nível de proficiência, escolha do próximo card) ficam em código sem dependência de interface e são 100% cobertas por testes, inclusive com **simulação de alunos**. Um iniciante simulado não recebe o nível 4 antes de passar pelos níveis 2 e 3.
- **Offline-first com log de eventos.** O app só acrescenta eventos e sincroniza depois, o que evita conflitos entre aparelhos.
- **Conteúdo com rastreabilidade.** Os roteiros são originais, nunca leitura de trechos, e cada afirmação pode ser ligada à sua fonte. Cada fonte tem licença e visibilidade próprias.
- **Cadeia de suprimentos.** Dependências do backend travadas com hash, ações do CI fixadas por versão e atualização semanal automatizada.
- **Segredos fora do código,** com teste que falha se uma chave aparecer em arquivo de exemplo.
- **Custo sob controle.** Áudio tratado como cache guiado pelo agendador, com limite de espaço e liberação do que já foi aprendido.

## Como foi construído com IA

O NetWise é desenvolvido com agentes de IA sob um processo rígido: pedido entendido e reescrito, **plano aprovado antes do código**, uma fase por vez, testes a cada etapa, revisão independente de código e de segurança e verificação real antes de declarar algo pronto. A IA também é parte do produto: um pipeline transforma fontes autorizadas em cards verificados e narrados em português do Brasil.

## Roadmap

- [x] Fundação: monorepo, CI, infraestrutura como código
- [x] Protótipo clicável da interface
- [ ] Fase 1: app offline com agendador e progressão adaptativa
- [ ] Fase 2: contas, API e sincronização
- [ ] Fase 3: fábrica de conteúdo e painel de curadoria
- [ ] Fase 4: teste de laboratório com usuários reais
- [ ] Fase 5: novidades e polimento
- [ ] Fase 6: lançamento comercial

---

## English summary

**NetWise** is an Android spaced-repetition app that delivers short audio cards about networking and tech in a vertical feed, with active-recall questions and an FSRS scheduler. It is offline-first (Flutter), backed by a stateless FastAPI service, Postgres and an AI content pipeline (Claude and Gemini) that turns licensed sources into verified, narrated cards. The domain logic is pure and fully tested, including student simulations. This repository is a showcase; the source code is private because the product will be sold.

## Direitos

© 2026 Mateus Rios. Todos os direitos reservados. Este repositório é uma apresentação do projeto; não concede licença de uso do código do NetWise.
