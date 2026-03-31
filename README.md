# Enfermeiro Navegador · Oncologia v2.0

Plataforma web para suporte ao Enfermeiro Navegador em Oncologia.

## ⚡ Deploy no Vercel

### Opção 1 — Vercel CLI (recomendado)
```bash
npm install -g vercel
cd enfermeiro-navegador
npm install
vercel
```

### Opção 2 — GitHub + Vercel Dashboard
1. Crie repositório no GitHub e faça push desta pasta
2. Acesse https://vercel.com → "New Project"
3. Importe o repositório
4. Framework Preset: **Vite**
5. Clique em **Deploy**

### Opção 3 — Drag & Drop no Vercel
1. `npm install && npm run build` (gera pasta `dist/`)
2. Arraste a pasta `dist/` em https://vercel.com/new

## 🔧 Desenvolvimento local
```bash
npm install
npm run dev
```

## 📦 Build de produção
```bash
npm run build
# Saída em ./dist/
```

## ✅ Funcionalidades
- Dashboard com alertas clínicos
- Cadastro completo de pacientes
- Jornada do paciente (timeline editável)
- Calendário de retornos
- Indicadores & Métricas
- Calculadoras: SC DuBois, Cockcroft-Gault
- Escalas: Karnofsky, ECOG
- Roteiros clínicos e efeitos adversos por tratamento
- Tradutor PT/EN offline
- Ferramentas: checklist, notas, textos rápidos
- Gestão de instituições
