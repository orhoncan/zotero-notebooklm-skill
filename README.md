# Zotero ↔ NotebookLM Skill for Claude Code

Bidirectional sync between your Zotero library and Google NotebookLM — powered by Claude Code and MCP.

Zotero kütüphaneniz ile Google NotebookLM arasında iki yönlü senkronizasyon — Claude Code ve MCP ile.

---

## What It Does / Ne Yapar

- **Zotero → NotebookLM:** Select a Zotero collection, create a NotebookLM notebook, and upload all papers as sources — with annotations as separate sources.
- **NotebookLM → Zotero:** Use deep research to discover new papers, then add them to both NotebookLM and Zotero simultaneously.
- **Generate outputs:** Podcasts, slides, videos, infographics, literature maps, comparative summaries — all from your Zotero collection.
- **Optional Readwise integration:** Pull your highlights into the notebook for richer context.

---

- **Zotero → NotebookLM:** Zotero koleksiyonu seç, NotebookLM defteri oluştur, tüm makaleleri kaynak olarak yükle — anotasyonlar ayrı kaynak olarak eklenir.
- **NotebookLM → Zotero:** Deep research ile yeni makaleler bul, hem NotebookLM'e hem Zotero'ya aynı anda ekle.
- **Çıktı üret:** Podcast, slayt, video, infografik, literatür haritası, karşılaştırmalı özet — hepsi Zotero koleksiyonundan.
- **Opsiyonel Readwise entegrasyonu:** Highlight'larınızı deftere çekerek daha zengin bağlam sağlayın.

## Prerequisites / Ön Koşullar

| Requirement | Installation |
|---|---|
| [Claude Code](https://claude.ai/download) | CLI or Desktop |
| [Zotero MCP](https://github.com/54yyyu/zotero-mcp) (write support) | `uv tool install zotero-mcp-server` |
| [NotebookLM MCP](https://github.com/jacob-bd/notebooklm-mcp-cli) | `uv tool install notebooklm-mcp-cli` |
| [Zotero](https://www.zotero.org/) desktop app | Running with local API enabled |

### MCP Configuration / MCP Yapılandırması

Add to your `~/.claude.json` under `"mcpServers"`:

```json
{
  "zotero-mcp": {
    "type": "stdio",
    "command": "zotero-mcp",
    "args": [],
    "env": {
      "ZOTERO_LOCAL": "true"
    }
  },
  "notebooklm-mcp": {
    "type": "stdio",
    "command": "notebooklm-mcp",
    "args": [],
    "env": {}
  }
}
```

### NotebookLM Authentication

```bash
nlm login
```

### Zotero Local API

Enable in Zotero: **Edit → Settings → Advanced → Allow other applications on this computer to communicate with Zotero**

## Installation / Kurulum

```bash
# Create skill directory / Skill dizinini oluştur
mkdir -p ~/.claude/skills/zotero-notebooklm

# Copy skill file / Skill dosyasını kopyala
cp SKILL.md ~/.claude/skills/zotero-notebooklm/SKILL.md
```

Or as a one-liner / Tek komutla:

```bash
mkdir -p ~/.claude/skills/zotero-notebooklm && curl -sL https://raw.githubusercontent.com/orhondagtekin/zotero-notebooklm-skill/main/SKILL.md -o ~/.claude/skills/zotero-notebooklm/SKILL.md
```

The skill appears immediately in Claude Code — no restart needed.

Skill, Claude Code'da hemen görünür — yeniden başlatma gerekmez.

## Usage / Kullanım

### Quick Start

```
/zotero-notebooklm
```

Or describe what you want naturally:

```
Zotero'daki EconAgent koleksiyonuyla NotebookLM defteri oluştur
```

### Modes / Modlar

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Interactive** | No collection name | Lists collections, asks for selection, offers output choices |
| **Fast** | Collection name provided | Creates notebook + uploads sources, stops |

### Interactive Commands / İnteraktif Komutlar

Use these during or after the pipeline:

| Command | Action |
|---------|--------|
| `listele` | List Zotero collections |
| `seç N` | Select collection #N |
| `hepsini yükle` | Upload all papers without confirmation |
| `podcast` | Generate Audio Overview |
| `slayt` | Generate slide deck |
| `video` | Generate video |
| `infografik` | Generate infographic |
| `harita` | Generate literature map |
| `özet` | Generate comparative summary |
| `sorgu "..."` | Ask a question to the notebook |
| `genişlet` | Find new sources via deep research |
| `readwise` | Include Readwise highlights |
| `durum` | Check output generation status |
| `indir` | Download ready outputs |
| `rapor` | Show progress report |

## Pipeline / Akış

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  1. Collection   │────→│  2. Create       │────→│  3. Upload      │
│     Selection    │     │     Notebook     │     │     Sources     │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                        ┌─────────────────┐              │
                        │  4. Readwise     │◄─────────(optional)
                        │     (optional)   │
                        └────────┬────────┘
                                 │
┌─────────────────┐     ┌────────▼────────┐     ┌─────────────────┐
│  7. Report      │◄────│  5. Output      │────→│  6. Deep        │
│                 │     │     Selection   │     │     Research    │
└─────────────────┘     └─────────────────┘     │   (optional)    │
                                                └─────────────────┘
                                                  ↕ Zotero sync
```

## Examples / Örnekler

### Create a notebook from a collection

```
> Stablecoins koleksiyonuyla defter oluştur, podcast ve literatür haritası üret

Setup: Zotero MCP ✓, NotebookLM MCP ✓
Koleksiyon: Stablecoins (3 makale)
Defter oluşturuldu: Stablecoins
1/3 kaynak yüklendi...
2/3 kaynak yüklendi...
3/3 kaynak yüklendi...
Podcast oluşturuluyor...
Literatür haritası hazırlanıyor...
```

### Expand with deep research

```
> genişlet

Boşluk analizi yapılıyor...
Eksik perspektifler: merkez bankası regülasyon yaklaşımları, piyasa mikroyapısı
Deep research başlatıldı (fast mode)...
Bulunan kaynaklar:
1. ECB Crypto-Assets Report — DOI: ... — Regülasyon perspektifi
2. BIS Stablecoin Paper — DOI: ... — Finansal stabilite
Hangilerini eklemek istersin? (numara veya "hepsini")
```

### Bidirectional sync

```
> hepsini

Zotero'da kontrol ediliyor... 2 yeni kaynak
→ ECB Crypto-Assets Report: Zotero'ya eklendi, Stablecoins koleksiyonuna atandı
→ BIS Stablecoin Paper: Zotero'ya eklendi, Stablecoins koleksiyonuna atandı
NotebookLM'e yükleniyor... 2/2 tamamlandı
```

## How It Works / Nasıl Çalışır

The skill orchestrates two MCP servers:

- **[54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp)** — Read/write access to your Zotero library (collections, items, annotations, fulltext, add by DOI/URL)
- **[jacob-bd/notebooklm-mcp-cli](https://github.com/jacob-bd/notebooklm-mcp-cli)** — Full NotebookLM control (create notebooks, add sources, generate audio/video/slides, research, query)

Claude Code reads the SKILL.md and follows the pipeline steps, calling MCP tools as needed.

## Limitations / Bilinen Kısıtlar

- NotebookLM source limit: 50 per notebook (skill auto-creates a second notebook if exceeded)
- NotebookLM auth sessions expire ~20 minutes — run `nlm login` if commands fail
- Deep research in `deep` mode takes ~5 minutes and may timeout
- Fulltext extraction depends on PDF availability in Zotero

## Related / İlgili

- [Original Twitter thread (TR)](https://x.com/) — Detailed walkthrough of the Zotero + NotebookLM workflow
- [Claude Code](https://claude.ai/download) — The AI assistant that runs this skill

## License

MIT
