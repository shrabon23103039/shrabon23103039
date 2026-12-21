<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="Shrabon Biswas, full-stack developer and AI/ML engineer" src="assets/hero-light.svg" width="100%">
</picture>

## Hi, I'm Shrabon

I write full-stack apps, backend APIs and ML models. Most of my code is TypeScript and Python, and I care about auth, testing and shipping things that run in Docker.

### Languages and tools

**Languages**<br>
<img src="https://skillicons.dev/icons?i=ts,js,py,html,css" alt="TypeScript, JavaScript, Python, HTML, CSS" />

**Frontend**<br>
<img src="https://skillicons.dev/icons?i=nextjs,react,tailwind" alt="Next.js, React, Tailwind CSS" />

**Backend**<br>
<img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,django" alt="Node.js, Express, FastAPI, Django" />

**Databases**<br>
<img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,supabase" alt="PostgreSQL, MongoDB, MySQL, Supabase" />

**ML**<br>
<img src="https://skillicons.dev/icons?i=pytorch" alt="PyTorch" />

**DevOps**<br>
<img src="https://skillicons.dev/icons?i=docker,git,github,githubactions,vercel,netlify" alt="Docker, Git, GitHub, GitHub Actions, Vercel, Netlify" />

### How I write backend code

Cookie-based JWT auth with rate limiting, the pattern behind my API projects:

```ts
import { Request, Response, NextFunction } from "express";
import rateLimit from "express-rate-limit";
import jwt from "jsonwebtoken";

export const limiter = rateLimit({ windowMs: 15 * 60 * 1000, limit: 100 });

export function requireAuth(req: Request, res: Response, next: NextFunction) {
  try {
    req.user = jwt.verify(req.cookies.token, process.env.JWT_SECRET!);
    next();
  } catch {
    res.status(401).json({ error: "unauthorized" });
  }
}
```

Beyond auth, I also work with bcrypt, OTP flows, and XSS and CSRF protection.

### Projects

| Repo | What it is | Built with |
|---|---|---|
| [NeuralForge](https://github.com/shrabon23103039/NeuralForge) | TypeScript project | TypeScript |
| CrisisDesk AI | Emergency report API: AI classification, duplicate detection, rate limiting, tests, Docker | Node.js, Express, PostgreSQL, Gemini |
| Nirapod | Emergency response app with a live incident map | Next.js, TypeScript, Supabase, Leaflet |
| CoWork | Multi-tenant booking API with conflict detection and refunds | FastAPI, SQLAlchemy, JWT, Docker |
| CNN–KAN | Liver ultrasound classifier, 97.76% accuracy, Grad-CAM explainability | PyTorch, ResNet18 |

### Contribution graph

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shrabon23103039/shrabon23103039/output/github-snake-dark.svg">
  <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/shrabon23103039/shrabon23103039/output/github-snake.svg" width="100%">
</picture>

### Top languages

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=shrabon23103039&layout=compact&hide_border=true&bg_color=00000000&text_color=c9d1d9&title_color=79c0ff">
  <img alt="Most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shrabon23103039&layout=compact&hide_border=true&bg_color=00000000&text_color=24292f&title_color=0550ae">
</picture>

### Contact

[Portfolio](https://shrabon-portfolio-psi.vercel.app) / [LinkedIn](https://www.linkedin.com/in/shrabon) / [Email](mailto:23103039@iubat.edu)
