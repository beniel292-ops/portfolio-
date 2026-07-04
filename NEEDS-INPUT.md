# NEEDS INPUT — Open Questions (knock these out fast)

These are the only gaps between "good portfolio" and "airtight portfolio." Answer what you can; each one closes a hole a recruiter or interviewer could poke at.

## 1. Missing headline projects (highest priority)
Your resume's top 3 projects are **not in your public GitHub** (`beniel292-ops`):
- [ ] **SmartHire** (Next.js 14 · FastAPI · Supabase · pgvector · Claude) — private? other account? not pushed? Grant access or paste the repo/README.
- [ ] **Board Resume Platform** (Next.js · Supabase) — where's the repo?
- [ ] **Resume Organizer** (Next.js · Supabase) — where's the repo?

Without these, the strongest projects on your resume can't be verified or linked.

## 2. Live deployment URLs
None of these expose a live URL — please provide (or deploy):
- [ ] internAI — Vercel URL?
- [ ] Personalized-ai (Personal Agent OS) — deployed anywhere?
- [ ] ai-job-description-analyzer — Vercel URL?
- [ ] project1 (Day-1 Resume Analyzer) — resume says "deployed to Vercel"; what's the URL?
- [ ] portfolio — live URL?

(Confirmed live already: 3d/GrowthSync → https://3d-blond.vercel.app · ex1 → https://ex1-eosin.vercel.app · FlipTrack upstream → https://fliptrack-psi.vercel.app)

## 3. Resume skills with no public-repo evidence
- [ ] **pgvector** — only tied to SmartHire (private). Public RAG uses ChromaDB. Can you show pgvector usage?
- [ ] **MySQL** — no repo uses it (you use PostgreSQL/Supabase; movie uses MongoDB/SQLite). Keep it or drop it?
- [ ] **MCP servers** — mentioned in achievements; no repo demonstrates MCP. Add a repo or soften the claim?

## 4. Family Trip Splitter backend
- [ ] The repo has only a static `index.html`. Where's the Google Apps Script backend code? Paste it or link a live demo so the "full-stack + CORS debugging" story is provable.

## 5. Video-Generator-
- [ ] Is there an actual working video generator, or is it currently the RAG core + the OmniVideo design doc? (Code shows the latter.) If it's design-only, we'll present it as a "systems design" writing sample, not a built product.

## 6. Metrics (nice to have, boosts every project)
- [ ] Any real numbers? users, requests handled, latency, retrieval accuracy, "reduced X by Y%". Currently **no project has measured metrics** — even one real number per featured project helps.

## 7. Housekeeping confirmations
- [ ] `movie` repo commits a `.env` file — OK to rotate the TMDB key and add `.env` to `.gitignore`?
- [ ] `movie` declares bcryptjs/jsonwebtoken/mongodb/sqlite3 but the code only does TMDB search — implement auth/DB, or drop the deps?
- [ ] Rename `3d` → `growthsync` and archive/private `ex1` and `signin`? (Cleaner GitHub for recruiters.)
- [ ] OK to present `Rag-Ai` + `AI-resume-analyzer...` + `Video-Generator-` as ONE case study (they're the same codebase)?

## 8. For the portfolio build
- [ ] Do you want to reuse your existing `portfolio` repo (drop the extracted data into `src/data/*.ts`) or start fresh?
- [ ] Which 6 projects go in "Featured"? (My ranked pick: ai-Research-Analyzer, internAI, Personalized-ai, Rag-Ai, project1, JD-analyzer.)
- [ ] Screenshots: you'll capture them — see each repo's "Best Screenshots" in portfolio-data.md for exactly which screens.
