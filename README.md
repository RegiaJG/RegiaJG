<a id="top"></a>
<div align="center">

# Lucas Costa Nogueira
### Software Engineering Student · Web Designer · AI Developer

*I turn real problems into functional digital products — from pixel-perfect interfaces to full-stack systems.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucas-nogueira-017b12191)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:D-Gothsublime@hotmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5547991323089)
[![Portfolio](https://img.shields.io/badge/regiajg--webdesigner.com-C9A84C?style=for-the-badge&logo=globe&logoColor=white)](https://regiajg-webdesigner.com)
![Location](https://img.shields.io/badge/Camboriú,_SC-Brazil-green?style=for-the-badge)

**🌐 Language / Idioma:** [🇺🇸 English](#english) · [🇧🇷 Português](#portugues)

</div>

---

<a id="english"></a>
## 🇺🇸 English

## 🧠 About Me

I'm a **Software Engineering** student (Descomplica UniAmérica) with a specialization in **User Experience (240h)** and a growing track record in professional web design and full-stack product development.

My work spans two parallel tracks: **web design** (brand-aligned sites that convert, built from scratch with Next.js and TypeScript) and **AI tooling** (Python-based workflow automation, local LLMs, and productivity systems).

I have a background in **entrepreneurship**, **team management**, and **digital marketing**, which allows me to see technology as a strategic lever — not just a tool. I design for business outcomes, then build until it ships.

Current active projects: **RegiaJG WebDesigner** (portfolio + services site), **DPSports Giro da Sorte** (full-stack PWA with admin system), **BSDisparos** (WhatsApp campaign platform with direct Meta API integration), and **GinanRM** (migrating from Ghost.io to a self-built Next.js infoproduct platform).

---

## 🛠️ Stack & Technologies

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

<br/>

**Web & Frontend**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)

<br/>

**Backend & Infrastructure**

![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

<br/>

**AI & Automation**

![Whisper](https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logoColor=white)
![Stable Diffusion](https://img.shields.io/badge/Stable_Diffusion-8B5CF6?style=for-the-badge&logoColor=white)

<br/>

**Design & UX**

![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-00C4CC?style=for-the-badge&logo=canva&logoColor=white)

---

## 🚀 Featured Projects

### 🎰 DPSports Giro da Sorte — Full-Stack Promotional PWA
> *Complete web application: animated roulette + admin panel + authentication system + real-time delivery tracking.*

- **Progressive Web App** (installable, service worker, offline-ready) deployed on Vercel
- Multi-role authentication system via **Supabase Auth** (admin + collaborators with permission scoping)
- Admin dashboard with code generation, paginated history, PDF export, search and month filters
- Animated canvas roulette with procedural Web Audio, **configurable prize weights** via database
- Serverless API layer (`/api/codes`, `/api/settings`) with JWT auth and delivery status tracking
- Featured winners widget, custom ranking banner generation via Canvas API
- Seasonal theming engine — 15 configurable visual themes swapped via a content calendar, built with a contrast-first color system so the roulette stays readable in every theme
- Web Push notification system (VAPID keys + native Vercel Cron scheduling, admin compose/broadcast/schedule UI)
- **Stack:** Vanilla JS · Supabase (PostgreSQL + Auth + RLS) · Vercel Serverless · Canvas API · Web Audio API · PWA

---

### 📲 BSDisparos — WhatsApp Campaign & Broadcast Platform
> *B2B tool for running WhatsApp Business campaigns straight against the Meta Graph API — no third-party BSP in the middle.*

- Own authentication system (scrypt-hashed passwords, signed cookie sessions) — the browser only ever talks to serverless functions, never directly to the database
- Lead sanitization pipeline: merge, dedupe, phone/name normalization
- Visual template builder with live preview and Meta approval-status tracking
- Link shortener with atomic click-count tracking for campaign attribution
- Full conversion funnel analytics — sent → delivered → read → clicked → replied → opt-out — segmentable by origin/affiliate/funnel stage
- A/B template variant system with weighted rotation and per-variant result comparison
- Webhook layer processing delivery/read/failed status events and inbound replies, with automatic opt-out detection by keyword
- **Stack:** Vercel Serverless · Supabase (PostgreSQL + Storage) · WhatsApp Business (Meta Graph API, direct integration) · Vanilla JS
- Backend and dashboard fully built and tested end-to-end with synthetic data; first live send is pending Meta Business Manager verification

---

### 🌐 RegiaJG WebDesigner — Professional Portfolio & Services Site
> *Bilingual (PT/BR + EN) portfolio site presenting web design services, packages, pricing and work process.*

- Fully bilingual with language toggle — all content, pricing and legal copy in both languages
- Interactive shopping cart: package + add-on selection generates a pre-filled WhatsApp quote message
- Six-tier pricing model (Essencial → Consulte) with transparent feature lists and portfolio references
- Add-ons catalog: domain, hosting/maintenance, copywriting, SEO+GEO, express delivery, translations
- `/como-trabalhamos` page: 7-step work process, rules, refund policy — all documented
- **Stack:** Next.js · TypeScript · Tailwind CSS · Framer Motion

---

### 📖 Umbrais de Velarion — Interactive Fantasy World Portal
> *Blog/portal for an original RPG universe (Velário) with multiple story arcs, lore and character content.*

- Structured content portal covering 5 major narrative arcs: História Principal, Pacto Adamantino, Teocracia de Asteria, Veliganur and Ermos
- Custom typography: **Cinzel** (display) + **Crimson Pro** (body) + **Space Mono** (accents) — tuned for fantasy atmosphere
- Ember/gold/myst color palette built with **Tailwind CSS v4**
- **Stack:** Next.js 16 · React 19 · TypeScript · Tailwind CSS v4 · Framer Motion · [Live](https://umbrais-de-velarion.vercel.app)

---

### 🎙️ Escriba — AI-Powered Meeting Transcription & Summarization
> *Desktop Python application that converts hours of meetings into quick-read documents — 100% local.*

- Local audio transcription with **OpenAI Whisper** (no cloud, no cost)
- Intelligent summarization via **local LLM with Ollama** — zero internet required after setup
- Modern GUI with **CustomTkinter**, dark mode, project management and agent profiles
- PDF report generation with ReportLab · **41 documented test cycles** (v0.1 → v4.1) in production
- Result: 4-hour meetings → 10–20 min of reading
- Developed as a **University Extension Project (PEX)** — Descomplica UniAmérica

---

### 🤖 GinanRM — AI Educational Platform (migrating to a full infoproduct marketplace)
> *Content platform on AI, automation and computer vision for the Brazilian market — moved off Ghost.io onto a self-built Next.js platform, now growing into its own Hotmart/Kiwify-style marketplace.*

- Migrated the full site from **Ghost.io** to a custom **Next.js 14** build (legacy Ghost theme kept only as a content-migration reference)
- Building proprietary infoproduct infrastructure: own checkout, member area, social-DRM protected PDFs, and a chained multi-tier affiliate network (no third-party platform dependency)
- Visual identity built from scratch: logo, palette, UI/UX — **Cyberpunk Goth** aesthetic
- **Stack:** Next.js 14 · React 18 · TypeScript — Supabase (auth/DB/storage) integration in progress

---

## 🎨 Web Design Portfolio

Eight sites built from scratch for real business segments — all deployed on Vercel:

| Project | Segment | Tier | Stack | Live |
|---|---|---|---|---|
| Iron & Blade Barbershop | Barbershop | Essencial | Next.js · TS · Tailwind | [→](https://iron-blade-barbershop-site.vercel.app) |
| Alma Negra Bistrô | Restaurant | Profissional | Next.js · TS · Tailwind · Resend | [→](https://alma-negra-bistr-site-sloq.vercel.app) |
| FORGE Training Center | Gym / Fitness | Profissional | Next.js · TS · Tailwind | [→](https://forge-training-center-site.vercel.app) |
| Lucas Meireles Fotografia | Photography | Profissional | Next.js · TS · Tailwind · Custom Cursor | [→](https://lucas-meireles-fotografia-site.vercel.app) |
| Vita Clinic | Healthcare | Premium | Next.js · TS · Tailwind | [→](https://vita-clinic-site.vercel.app) |
| Élite Imóveis | Real Estate | Premium | Next.js · TS · Tailwind | [→](https://elite-imoveis-site.vercel.app) |
| Monteiro & Associados | Law Firm | Premium | Next.js · TS · Tailwind | [→](https://monteiro-associados-site.vercel.app) |
| Flowly | SaaS / Product | SaaS | Next.js · TS · Tailwind | [→](https://flowly-site-rose.vercel.app) |

> All projects use a consistent base: **Next.js · TypeScript · Tailwind CSS · Framer Motion · Lucide React**.
> Each site has a fully custom design, typography and identity — no templates.

---

### 🍺 Panamex Camboriú — Brand Identity & Website
> *Complete brand identity system plus a custom-built site for a craft beer brand from Balneário Camboriú/SC.*

- Full logo suite: gold, black and negative variants
- Label design for multiple beer styles: American Lager, IPA, Pilsen, Doppel Bock, Weiss, cocktails
- Brand guidelines, typography and design manual
- Site in development: horizontal top header, video hero, banner-card sections, product/about/contact pages, custom Myriad Pro + mono type system
- **Stack:** Next.js 16 · TypeScript · Tailwind CSS v4

---

## 📚 Education

### 🎓 Bachelor's in Software Engineering
**Descomplica UniAmérica** *(in progress)*
RA: 2611263

**Completed modules (certificates):**

| Certificate | Type | Hours | Issued |
|---|---|---|---|
| User Experience | Specialist Certificate | 240h | Mar 2026 |
| Programming Basics | Specialist Certificate | 160h | May 2026 |
| Produtividade e Organização | Micro-certificate | 30h | May 2026 |
| Soft Skills com Porta dos Fundos | Micro-certificate | 30h | May 2026 |
| Ferramentas e Aplicações da IA | Micro-certificate | 10h | May 2026 |
| Introdução ao Desenvolvimento Web | Micro-certificate | 10h | May 2026 |

> **480h** of certified modules · All issued by Descomplica Faculdade Digital

### 📄 University Extension Project (PEX)
**Escriba: Automação de Transcrição e Resumos de Reuniões com IA**
Descomplica UniAmérica · Published in *SPOTTED UniAmérica Anais 2024* (p. 76)
Applied to **Projeto Portal** (indie RPG game studio) — solved a communication bottleneck by automating 2–4h meeting recordings into structured PDF summaries using Whisper + Gemini 2.5 Pro · 50h of practical work

---

## 💼 Professional Experience

**🖥️ Freelance Web Designer — RegiaJG** *(2025 – present)*
Building brand-aligned websites from scratch for local businesses and professionals. Full end-to-end delivery: briefing, design, development, SEO, deploy and post-launch support.

**🎬 Freelancer — Image Production & Editing** *(2023 – present)*
Visual production and content creation — experience that directly feeds into UX sensibility and brand identity work.

**🏢 Founder & Manager — Império dos Brinquedos** *(Aug/2022 – Mar/2025)*
Full management of an inflatable toy and event equipment rental company. Strategic planning, logistics, customer service, maintenance and digital marketing with paid traffic.

**🏪 Night Replenishment Supervisor — SDB Comércio de Alimentos** *(Nov/2020 – Jan/2022)*
Night team leadership, inventory management, visual merchandising and store operations in Balneário Camboriú/SC.

---

## 🌍 Advanced English

Advanced reading and listening comprehension — no barriers consuming technical documentation, international repositories and AI research content.

---

<div align="center">

*"I identify the bottleneck. I design the solution. I deliver it working."*

**[↑ Back to top](#top)** · **[🇧🇷 Ver em Português](#portugues)**

</div>

---

<a id="portugues"></a>
## 🇧🇷 Português

## 🧠 Sobre Mim

Sou estudante de **Engenharia de Software** (Descomplica UniAmérica) com especialização em **Experiência do Usuário (240h)** e um histórico crescente em web design profissional e desenvolvimento de produtos full-stack.

Meu trabalho segue duas frentes paralelas: **web design** (sites alinhados à marca que convertem, construídos do zero com Next.js e TypeScript) e **ferramentas de IA** (automação de fluxo de trabalho em Python, LLMs locais e sistemas de produtividade).

Tenho background em **empreendedorismo**, **gestão de equipes** e **marketing digital**, o que me permite enxergar tecnologia como alavanca estratégica — não só uma ferramenta. Eu desenho pensando em resultado de negócio, e depois construo até entregar funcionando.

Projetos ativos no momento: **RegiaJG WebDesigner** (portfólio + site de serviços), **DPSports Giro da Sorte** (PWA full-stack com sistema administrativo), **BSDisparos** (plataforma de campanhas via WhatsApp com integração direta à API da Meta) e **GinanRM** (migrando do Ghost.io pra uma plataforma própria de infoprodutos em Next.js).

---

## 🛠️ Stack & Tecnologias

**Linguagens**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

<br/>

**Web & Frontend**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)

<br/>

**Backend & Infraestrutura**

![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

<br/>

**IA & Automação**

![Whisper](https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logoColor=white)
![Stable Diffusion](https://img.shields.io/badge/Stable_Diffusion-8B5CF6?style=for-the-badge&logoColor=white)

<br/>

**Design & UX**

![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-00C4CC?style=for-the-badge&logo=canva&logoColor=white)

---

## 🚀 Projetos em Destaque

### 🎰 DPSports Giro da Sorte — PWA Promocional Full-Stack
> *Aplicação web completa: roleta animada + painel admin + sistema de autenticação + rastreamento de entrega em tempo real.*

- **Progressive Web App** (instalável, service worker, funciona offline) hospedado na Vercel
- Sistema de autenticação multi-papel via **Supabase Auth** (admin + colaboradores com permissões escalonadas)
- Painel admin com geração de códigos, histórico paginado, exportação em PDF, busca e filtros por mês
- Roleta animada em canvas com Web Audio processual, **pesos de prêmio configuráveis** via banco de dados
- Camada de API serverless (`/api/codes`, `/api/settings`) com autenticação JWT e rastreamento de status de entrega
- Widget de ganhadores em destaque, geração de banner de ranking customizado via Canvas API
- Motor de temas sazonais — 15 temas visuais configuráveis, trocados via calendário de conteúdo, construído com um sistema de cor priorizando contraste pra roleta continuar legível em qualquer tema
- Sistema de notificações Web Push (chaves VAPID + agendamento nativo via Vercel Cron, interface admin de compor/disparar/agendar)
- **Stack:** Vanilla JS · Supabase (PostgreSQL + Auth + RLS) · Vercel Serverless · Canvas API · Web Audio API · PWA

---

### 📲 BSDisparos — Plataforma de Campanhas e Disparo via WhatsApp
> *Ferramenta B2B pra rodar campanhas de WhatsApp Business direto na API Graph da Meta — sem BSP terceirizado no meio.*

- Sistema de autenticação próprio (senhas com hash scrypt, sessão em cookie assinado) — o navegador só fala com as funções serverless, nunca direto com o banco
- Pipeline de higienização de leads: merge, deduplicação, normalização de telefone/nome
- Construtor visual de templates com preview ao vivo e rastreamento de status de aprovação da Meta
- Encurtador de links com contagem de clique atômica pra atribuição de campanha
- Funil de conversão completo — enviado → entregue → lido → clicou → respondeu → opt-out — segmentável por origem/afiliado/etapa do funil
- Sistema de variantes A/B de template com rotação por peso e comparação de resultado por variante
- Camada de webhook processando eventos de status (entrega/leitura/falha) e respostas recebidas, com detecção automática de opt-out por palavra-chave
- **Stack:** Vercel Serverless · Supabase (PostgreSQL + Storage) · WhatsApp Business (API Graph da Meta, integração direta) · Vanilla JS
- Backend e painel totalmente construídos e testados ponta a ponta com dados sintéticos; primeiro disparo real aguarda verificação do Business Manager da Meta

---

### 🌐 RegiaJG WebDesigner — Portfólio Profissional & Site de Serviços
> *Site de portfólio bilíngue (PT-BR + EN) apresentando serviços de web design, pacotes, preços e processo de trabalho.*

- Totalmente bilíngue com alternador de idioma — todo conteúdo, preços e textos legais nos dois idiomas
- Carrinho de compras interativo: seleção de pacote + adicionais gera uma mensagem de orçamento pré-preenchida pro WhatsApp
- Modelo de precificação em seis níveis (Essencial → Consulte) com listas de recursos transparentes e referências de portfólio
- Catálogo de adicionais: domínio, hospedagem/manutenção, copywriting, SEO+GEO, entrega expressa, traduções
- Página `/como-trabalhamos`: processo de trabalho em 7 etapas, regras, política de reembolso — tudo documentado
- **Stack:** Next.js · TypeScript · Tailwind CSS · Framer Motion

---

### 📖 Umbrais de Velarion — Portal Interativo de Mundo de Fantasia
> *Blog/portal de um universo de RPG original (Velário) com múltiplos arcos narrativos, lore e conteúdo de personagens.*

- Portal de conteúdo estruturado cobrindo 5 grandes arcos narrativos: História Principal, Pacto Adamantino, Teocracia de Asteria, Veliganur e Ermos
- Tipografia customizada: **Cinzel** (display) + **Crimson Pro** (corpo) + **Space Mono** (acentos) — ajustada pra atmosfera de fantasia
- Paleta ember/gold/myst construída com **Tailwind CSS v4**
- **Stack:** Next.js 16 · React 19 · TypeScript · Tailwind CSS v4 · Framer Motion · [Live](https://umbrais-de-velarion.vercel.app)

---

### 🎙️ Escriba — Transcrição e Resumo de Reuniões com IA
> *Aplicação desktop em Python que transforma horas de reunião em documentos de leitura rápida — 100% local.*

- Transcrição de áudio local com **OpenAI Whisper** (sem nuvem, sem custo)
- Resumo inteligente via **LLM local com Ollama** — zero internet necessária depois da configuração
- Interface moderna com **CustomTkinter**, modo escuro, gestão de projetos e perfis de agente
- Geração de relatório em PDF com ReportLab · **41 ciclos de teste documentados** (v0.1 → v4.1) em produção
- Resultado: reuniões de 4 horas → 10–20 minutos de leitura
- Desenvolvido como **Projeto de Extensão Universitária (PEX)** — Descomplica UniAmérica

---

### 🤖 GinanRM — Plataforma Educacional de IA (migrando pra um marketplace completo de infoprodutos)
> *Plataforma de conteúdo sobre IA, automação e visão computacional pro mercado brasileiro — saiu do Ghost.io pra uma plataforma própria em Next.js, e agora está crescendo pro próprio marketplace estilo Hotmart/Kiwify.*

- Migrou o site inteiro do **Ghost.io** pra uma construção própria em **Next.js 14** (tema Ghost legado mantido só como referência de migração de conteúdo)
- Construindo infraestrutura própria de infoprodutos: checkout próprio, área de membros, PDFs protegidos por DRM social, e rede de afiliados em cadeia multinível (sem depender de plataforma terceira)
- Identidade visual construída do zero: logo, paleta, UI/UX — estética **Cyberpunk Goth**
- **Stack:** Next.js 14 · React 18 · TypeScript — integração com Supabase (auth/banco/storage) em andamento

---

## 🎨 Portfólio de Web Design

Oito sites construídos do zero pra segmentos de negócio reais — todos hospedados na Vercel:

| Projeto | Segmento | Nível | Stack | Live |
|---|---|---|---|---|
| Iron & Blade Barbershop | Barbearia | Essencial | Next.js · TS · Tailwind | [→](https://iron-blade-barbershop-site.vercel.app) |
| Alma Negra Bistrô | Restaurante | Profissional | Next.js · TS · Tailwind · Resend | [→](https://alma-negra-bistr-site-sloq.vercel.app) |
| FORGE Training Center | Academia / Fitness | Profissional | Next.js · TS · Tailwind | [→](https://forge-training-center-site.vercel.app) |
| Lucas Meireles Fotografia | Fotografia | Profissional | Next.js · TS · Tailwind · Cursor Customizado | [→](https://lucas-meireles-fotografia-site.vercel.app) |
| Vita Clinic | Saúde | Premium | Next.js · TS · Tailwind | [→](https://vita-clinic-site.vercel.app) |
| Élite Imóveis | Imobiliária | Premium | Next.js · TS · Tailwind | [→](https://elite-imoveis-site.vercel.app) |
| Monteiro & Associados | Escritório de Advocacia | Premium | Next.js · TS · Tailwind | [→](https://monteiro-associados-site.vercel.app) |
| Flowly | SaaS / Produto | SaaS | Next.js · TS · Tailwind | [→](https://flowly-site-rose.vercel.app) |

> Todos os projetos usam uma base consistente: **Next.js · TypeScript · Tailwind CSS · Framer Motion · Lucide React**.
> Cada site tem design, tipografia e identidade totalmente customizados — sem templates.

---

### 🍺 Panamex Camboriú — Identidade de Marca & Site
> *Sistema completo de identidade de marca mais um site customizado pra uma marca de cerveja artesanal de Balneário Camboriú/SC.*

- Suíte completa de logo: variantes dourada, preta e negativa
- Design de rótulo pra múltiplos estilos de cerveja: American Lager, IPA, Pilsen, Doppel Bock, Weiss, coquetéis
- Manual de marca, tipografia e guia de identidade
- Site em desenvolvimento: header horizontal no topo, hero em vídeo, seções de banner em cards, páginas de produto/sobre/contato, sistema tipográfico Myriad Pro + mono customizado
- **Stack:** Next.js 16 · TypeScript · Tailwind CSS v4

---

## 📚 Formação

### 🎓 Bacharelado em Engenharia de Software
**Descomplica UniAmérica** *(em andamento)*
RA: 2611263

**Módulos concluídos (certificados):**

| Certificado | Tipo | Horas | Emitido |
|---|---|---|---|
| Experiência do Usuário | Certificado de Especialização | 240h | Mar 2026 |
| Fundamentos de Programação | Certificado de Especialização | 160h | Mai 2026 |
| Produtividade e Organização | Microcertificado | 30h | Mai 2026 |
| Soft Skills com Porta dos Fundos | Microcertificado | 30h | Mai 2026 |
| Ferramentas e Aplicações da IA | Microcertificado | 10h | Mai 2026 |
| Introdução ao Desenvolvimento Web | Microcertificado | 10h | Mai 2026 |

> **480h** de módulos certificados · Todos emitidos pela Descomplica Faculdade Digital

### 📄 Projeto de Extensão Universitária (PEX)
**Escriba: Automação de Transcrição e Resumos de Reuniões com IA**
Descomplica UniAmérica · Publicado nos *Anais SPOTTED UniAmérica 2024* (p. 76)
Aplicado no **Projeto Portal** (estúdio indie de jogos de RPG) — resolveu um gargalo de comunicação automatizando gravações de reunião de 2 a 4h em resumos estruturados em PDF usando Whisper + Gemini 2.5 Pro · 50h de trabalho prático

---

## 💼 Experiência Profissional

**🖥️ Web Designer Freelancer — RegiaJG** *(2025 – atual)*
Construção de sites alinhados à marca, do zero, pra negócios locais e profissionais. Entrega ponta a ponta completa: briefing, design, desenvolvimento, SEO, deploy e suporte pós-lançamento.

**🎬 Freelancer — Produção e Edição de Imagem** *(2023 – atual)*
Produção visual e criação de conteúdo — experiência que alimenta diretamente a sensibilidade de UX e o trabalho de identidade de marca.

**🏢 Fundador & Gestor — Império dos Brinquedos** *(Ago/2022 – Mar/2025)*
Gestão completa de uma empresa de locação de brinquedos infláveis e equipamentos para eventos. Planejamento estratégico, logística, atendimento ao cliente, manutenção e marketing digital com tráfego pago.

**🏪 Supervisor de Reposição Noturna — SDB Comércio de Alimentos** *(Nov/2020 – Jan/2022)*
Liderança de equipe noturna, gestão de estoque, merchandising visual e operação de loja em Balneário Camboriú/SC.

---

## 🌍 Inglês Avançado

Compreensão avançada de leitura e escuta — sem barreiras pra consumir documentação técnica, repositórios internacionais e conteúdo de pesquisa em IA.

---

<div align="center">

*"Eu identifico o gargalo. Eu desenho a solução. Eu entrego funcionando."*

**[↑ Voltar ao topo](#top)** · **[🇺🇸 View in English](#english)**

</div>

---

## 📈 GitHub Stats

<div align="center">

![Lucas's GitHub Stats](https://github-readme-stats-liart-rho-71.vercel.app/api?username=RegiaJG&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true)
![Top Languages](https://github-readme-stats-liart-rho-71.vercel.app/api/top-langs/?username=RegiaJG&layout=compact&theme=tokyonight&hide_border=true)

</div>
</content>
