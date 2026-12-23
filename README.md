<div align="center">

# 🌱 Sproutly

**The "Duolingo of plants": a daily habit app that turns today's weather and your plants' needs into simple care missions.**

[![Live demo](https://img.shields.io/badge/Live_demo-open_the_app-2e7d32?style=for-the-badge)](https://sprout-six-tau.vercel.app/)

![React](https://img.shields.io/badge/React-20232a?logo=react&logoColor=61dafb)
![Vite](https://img.shields.io/badge/Vite-646cff?logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47a248?logo=mongodb&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

**UPx · UniFacens · Mostra de Projetos 2026**

🇧🇷 *Estudo de caso: o código do projeto é privado. Resumo em português ao final.*

</div>

---

## Try it

**[sprout-six-tau.vercel.app](https://sprout-six-tau.vercel.app/)**

Open it on your phone for the best experience. Create an account with an e-mail and a password (no e-mail verification needed) and add your first plant.

> Plant identification uses the free plan of Pl@ntNet (500 identifications per day). If identification is unavailable, the app switches to a clearly labeled **demo mode**.


## The problem

Many people want plants at home, but keeping them alive is hard. Each species needs a different amount of water and light, and the weather changes what a plant needs *today*. Most plant apps are just lists and reminders, so people stop opening them after a few days.

We saw this as a **habit problem more than a knowledge problem**. The user doesn't only need information: they need a small reason to come back every day.

## What we built

Sproutly is a mobile-first web app that cares for your plants the way a language app teaches a language: small daily actions, clear rewards and a streak you don't want to lose.

- **Care guided by weather.** The app crosses today's weather (from the user's location) with each plant's profile.
- **Photo identification.** Take a photo and Pl@ntNet suggests the species. The app shows how sure it is and asks the user to confirm.
- **Health check-ups as quizzes.** A short quiz about the plant's condition, instead of a boring form.
- **4 daily missions.** They renew at midnight. Completing all four opens a chest (+50 suns).
- **Streak.** Counts the days in a row with at least one real care action (mission, check-up, photo or Buddy).
- **Buddy.** A virtual pet that makes the daily routine feel alive.
- **Plant-dex and garden.** Every plant keeps its watering interval, last watering and last check-up. Its status ("Thirsty", "Water in 3 days") is calculated from this data.
- **AI care assistant.** Answers gardening questions using the user's weather and their own plants.
- **Personal accounts.** Each user only sees and changes their own progress.

## Architecture

```mermaid
flowchart LR
    U["User (phone browser)"] --> FE["React + Vite front end"]
    FE -->|"weather, by location"| WX["Open-Meteo"]
    FE --> AUTH["api/auth · Better Auth"]
    FE --> STATE["api/state · save and load progress"]
    FE --> PHOTO["api/photo · plant photos"]
    FE --> ID["api/identify · photo identification"]
    FE --> ASK["api/ask · care assistant"]
    AUTH --> DB[("MongoDB")]
    STATE --> DB
    PHOTO --> BLOB[("Vercel Blob")]
    ID --> PN["Pl@ntNet API"]
    ASK --> GEM["Gemini API"]
```

The front end and the serverless functions live in the same project and are deployed together on Vercel.

## Key design decisions

- **Secrets stay on the server.** The Pl@ntNet and Gemini keys exist only in serverless functions, so the browser never sees them.
- **Honest AI.** Identification can be wrong, so the screen shows the confidence level and asks the user to check. If the AI is down, the app says it is in demo mode instead of pretending.
- **Missions only count real actions.** A watering mission is completed only when the user registers "I watered it now" on a plant. No fake checkboxes.
- **Status is calculated, not stored.** A plant saves its watering interval and last actions, and the app computes its situation every time. It can't get out of date.
- **Graceful fallbacks.** If the user denies location access, the weather falls back to São Paulo.
- **Free and simple services where possible.** Open-Meteo needs no key, and Pl@ntNet has a free plan, which kept the MVP light for a student project.
- **Game design with purpose.** Missions → suns → chest, plus streak and Buddy, all point to one goal: a daily care habit.

## Scope: what is in and what is out

For the MVP we focused on the daily loop (identify → care → mission → reward). Some ideas were left for later and are shown as "coming soon" in the app:

- Leagues, community and collective goals
- Password recovery and e-mail verification (they need an e-mail sending service)
- Push notifications

## Validation

We tested the app with real people during the project.

- **25 people** tested the app and **80%** finished the sign-up flow.
- Most of the people who did not finish were older users, less used to apps. This showed us that onboarding must be even simpler.

The project connects with four UN Sustainable Development Goals: **SDG 2** (Zero Hunger), **SDG 4** (Quality Education), **SDG 11** (Sustainable Cities) and **SDG 15** (Life on Land).

## Stack

| Layer | Technology |
|---|---|
| Front end | React · Vite · TypeScript |
| Back end | Vercel serverless functions (`api/`) |
| Authentication | Better Auth (e-mail and password) |
| Database | MongoDB |
| File storage | Vercel Blob |
| Plant identification | Pl@ntNet API |
| Weather | Open-Meteo |
| AI assistant | Google Gemini |
| Design | Figma ("UPX - Agro") |
| Hosting | Vercel |

## My role

I was responsible for:

- **Organizing the team's tasks** and keeping everyone aligned.
- **All the project documentation.**
- **User experience (UX)**: the user flows, the daily loop and how the app talks to the user.
- **Part of the visual design**: the mascot, the interface and the colors.
- **Implementing two integrations**: the weather API and the plant identification API.

The system was built by a team of five, with AI-assisted development (Claude).

## What I learned

Working on the experience showed me that a good app is made of small details: a clear next step on every screen, honest messages when something fails and rewards that feel fair. I also learned that organization and documentation are not "extra work": they are what lets five people build the same product at the same time.

## Glossary

| Term | Meaning |
|---|---|
| UPx | *Usina de Projetos Experimentais*, the UniFacens course where the project was created |
| Suns (*sóis*) | The in-app reward currency, earned with missions and chests |
| Streak | Number of days in a row with at least one care action |
| Buddy | The virtual pet of the app |
| Plant-dex | The user's collection of identified plants |
| Pl@ntNet | Open plant identification service used for photo recognition |
| SDG (*ODS*) | UN Sustainable Development Goals |

## Team

| Name | GitHub |
|---|---|---|
| Gustavo do Nascimento Ferreira | (https://github.com/gustavonascimentof) |
| Lucas Diniz Vargas | (https://github.com/luukz05) |
| João Andreas Tosto de Azevedo | (https://github.com/AndreasJx) |
| Nicolas Xavier Zanata |
| Rafael Martho Zanetti |

---

## Resumo em português

**O problema.** Muita gente quer ter plantas em casa, mas mantê-las vivas é difícil: cada espécie precisa de uma quantidade diferente de água e luz, e o clima do dia muda isso. A maioria dos aplicativos de plantas é só lista e lembrete, e as pessoas param de abrir depois de poucos dias. Vimos isso como um problema de **hábito** mais do que de conhecimento.

**A solução.** O Sproutly é um "Duolingo das plantas": um aplicativo web mobile-first que cruza o clima do dia com o perfil de cada planta e transforma o cuidado em pequenas ações diárias. Ele identifica plantas por foto (Pl@ntNet), faz check-ups de saúde em formato de quiz, tem 4 missões diárias com baú de recompensa, sequência de cuidado, um bichinho virtual (o Buddy), herbário (Plant-dex) e um assistente de IA (Gemini) que responde com o clima e as plantas do usuário. A IA mostra o nível de certeza e, se estiver indisponível, o app avisa que está em modo demonstração. As chaves das APIs ficam só nas funções serverless da Vercel.

**Meu papel.** Organizei as tarefas do grupo, fiz toda a documentação, cuidei da experiência do usuário e de parte do visual (mascote, interface e cores) e implementei as integrações de clima (Open-Meteo) e de identificação de plantas (Pl@ntNet).

**Resultado.** Projeto da UPx (UniFacens, Mostra de Projetos 2026), feito por uma equipe de 5 pessoas com desenvolvimento assistido por IA (Claude). Testamos com 25 pessoas, e 80% concluíram o cadastro. O app está no ar: [sprout-six-tau.vercel.app](https://sprout-six-tau.vercel.app/).
