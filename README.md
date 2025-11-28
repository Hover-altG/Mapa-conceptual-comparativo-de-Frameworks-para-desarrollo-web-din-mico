# Mapa conceptual comparativo de Frameworks para desarrollo web dinámico (2025)

```mermaid
graph TD
    A[Frameworks Desarrollo Web Dinámico 2025] --> B[Full-stack JavaScript/TypeScript]
    A --> C[Full-stack Otros Lenguajes]
    A --> D[Paradigmas Emergentes]

    B --> B1[Next.js<br>React + App Router<br>SSR/SSG/ISR]
    B --> B2[Nuxt 3<br>Vue + Nitro<br>SSR/SSG/Híbrido]
    B --> B3[SvelteKit<br>Svelte nativo<br>Mínimo JS]
    B --> B4[Remix<br>React + Web Standards<br>Loaders/Actions]
    B --> B5[Qwik + QwikCity<br>Resumable<br>0 KB inicial]

    C --> C1[Laravel + Livewire/Inertia<br>PHP]
    C --> C2[Rails + Hotwire<br>Ruby]
    C --> C3[Django + HTMX<br>Python]
    C --> C4[FastAPI + Frontend<br>Python]
    C --> C5[NestJS + Frontend<br>TypeScript]
    C --> C6[Blazor<br>C#]

    D --> D1[Signal-based<br>Qwik, SolidStart]
    D --> D2[Islands Architecture<br>Astro]
    D --> D3[Progressive Enhancement<br>Remix, HTMX]

    classDef lider fill:#00ff00,stroke:#333,color:black
    classDef fuerte fill:#ffff00,stroke:#333,color:black
    classDef bueno fill:#66ccff,stroke:#333,color:black
    classDef niche fill:#ff99cc,stroke:#333,color:black

    class B1 lider
    class B2,B3,C1 fuerte
    class B4,B5,C4,C5 bueno
    class C2,C3,C6 niche
