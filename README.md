# TALK — Tradutor Simultâneo com IA

Fale em português → transcreve → traduz via Claude API → reproduz no idioma escolhido com tom e velocidade aproximados da sua voz.

🌐 **[Abrir o TALK](https://SEU_USUARIO.github.io/talk)**

---

## Idiomas suportados

EN · ES · FR · DE · IT · JA

---

## Como usar

1. Acesse o link acima
2. Na primeira visita, cole sua chave da [Anthropic API](https://console.anthropic.com) — ela fica salva só no seu navegador
3. Selecione o idioma de destino
4. Clique no botão do microfone e fale em português
5. Clique novamente para parar — a tradução é reproduzida automaticamente

> Use **Chrome** ou **Edge** para compatibilidade completa com a Web Speech API.

---

## Publicar no GitHub Pages

```bash
git clone https://github.com/SEU_USUARIO/talk.git
cd talk

git init
git add .
git commit -m "feat: TALK tradutor simultâneo"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/talk.git
git push -u origin main
```

No GitHub: **Settings → Pages → Source: main / (root)** → Save

Seu app estará em `https://SEU_USUARIO.github.io/talk`

---

## Arquitetura

```
index.html   ← app completo (HTML + CSS + JS, sem dependências)
.gitignore
README.md
```

### Fluxo técnico

```
Microfone
  └─ Web Audio API  →  visualizador de onda  +  detecção de pitch
  └─ SpeechRecognition API  →  transcrição em português
       └─ Claude API  →  tradução
            └─ SpeechSynthesis API  →  reprodução com pitch/rate do usuário
```

### Segurança da chave API

A chave Anthropic é armazenada apenas no `localStorage` do navegador do usuário e enviada diretamente para `api.anthropic.com` — nunca passa por servidores externos.

---

## Stack

- HTML + CSS + JavaScript puro — zero dependências, zero build
- [Claude API](https://anthropic.com) — tradução
- Web Speech API — reconhecimento de fala e síntese de voz
- Web Audio API — visualização de onda e detecção de pitch
