# Zotero ↔ NotebookLM Skill for Claude Code

Bidirectional sync between your Zotero library and Google NotebookLM, powered by Claude Code and MCP.

## What It Does

- **Zotero → NotebookLM:** Select a Zotero collection, create a NotebookLM notebook, and upload all papers as sources, with annotations added as separate sources.
- **NotebookLM → Zotero:** Use deep research to discover new papers, then add them to both NotebookLM and Zotero simultaneously.
- **Generate outputs:** Podcasts, slides, videos, infographics, literature maps, comparative summaries, all from your Zotero collection.
- **Optional Readwise integration:** Pull your highlights into the notebook for richer context.

## Prerequisites

| Requirement | Installation |
|---|---|
| [Claude Code](https://claude.ai/download) | CLI or Desktop |
| [Zotero MCP](https://github.com/54yyyu/zotero-mcp) (write support) | `uv tool install zotero-mcp-server` |
| [NotebookLM MCP](https://github.com/jacob-bd/notebooklm-mcp-cli) | `uv tool install notebooklm-mcp-cli` |
| [Zotero](https://www.zotero.org/) desktop app | Running with local API enabled |

### MCP Configuration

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

## Installation

```bash
mkdir -p ~/.claude/skills/zotero-notebooklm

cp SKILL.md ~/.claude/skills/zotero-notebooklm/SKILL.md
```

Or as a one-liner:

```bash
mkdir -p ~/.claude/skills/zotero-notebooklm && curl -sL https://raw.githubusercontent.com/orhoncan/zotero-notebooklm-skill/main/SKILL.md -o ~/.claude/skills/zotero-notebooklm/SKILL.md
```

The skill appears immediately in Claude Code, with no restart needed.

## Usage

### Quick Start

```
/zotero-notebooklm
```

Or describe what you want naturally:

```
Create a NotebookLM notebook from my Zotero "EconAgent" collection
```

### Modes

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Interactive** | No collection name | Lists collections, asks for selection, offers output choices |
| **Fast** | Collection name provided | Creates notebook + uploads sources, stops |

### Interactive Commands

Use these during or after the pipeline. Commands work in both English and Turkish, and the skill replies in whatever language you write in.

| Command | Action |
|---------|--------|
| `list` / `listele` | List Zotero collections |
| `select N` / `seç N` | Select collection #N |
| `upload all` / `hepsini yükle` | Upload all papers without confirmation |
| `podcast` | Generate Audio Overview |
| `slides` / `slayt` | Generate slide deck |
| `video` | Generate video |
| `infographic` / `infografik` | Generate infographic |
| `map` / `harita` | Generate literature map |
| `summary` / `özet` | Generate comparative summary |
| `query "..."` / `sorgu "..."` | Ask a question to the notebook |
| `expand` / `genişlet` | Find new sources via deep research |
| `readwise` | Include Readwise highlights |
| `status` / `durum` | Check output generation status |
| `download` / `indir` | Download ready outputs |
| `report` / `rapor` | Show progress report |

## Pipeline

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

## Examples

### Create a notebook from a collection

```
> Create a notebook from my Stablecoins collection, generate podcast and literature map

Setup: Zotero MCP ✓, NotebookLM MCP ✓
Collection: Stablecoins (3 papers)
Notebook created: Stablecoins
1/3 sources uploaded...
2/3 sources uploaded...
3/3 sources uploaded...
Generating podcast...
Generating literature map...
```

### Expand with deep research

```
> genişlet

Running gap analysis...
Missing perspectives: central bank regulation approaches, market microstructure
Deep research started (fast mode)...
Sources found:
1. ECB Crypto-Assets Report - DOI: ... - Regulation perspective
2. BIS Stablecoin Paper - DOI: ... - Financial stability
Which ones to add? (number or "all")
```

### Bidirectional sync

```
> all

Checking Zotero... 2 new sources
→ ECB Crypto-Assets Report: added to Zotero, assigned to Stablecoins collection
→ BIS Stablecoin Paper: added to Zotero, assigned to Stablecoins collection
Uploading to NotebookLM... 2/2 complete
```

## How It Works

The skill orchestrates two MCP servers:

- **[54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp)**: Read/write access to your Zotero library (collections, items, annotations, fulltext, add by DOI/URL)
- **[jacob-bd/notebooklm-mcp-cli](https://github.com/jacob-bd/notebooklm-mcp-cli)**: Full NotebookLM control (create notebooks, add sources, generate audio/video/slides, research, query)

Claude Code reads the SKILL.md and follows the pipeline steps, calling MCP tools as needed.

## Limitations

- NotebookLM source limit: 50 per notebook (skill auto-creates a second notebook if exceeded)
- NotebookLM auth sessions expire after ~20 minutes, so run `nlm login` if commands fail
- Deep research in `deep` mode takes ~5 minutes and may timeout
- Fulltext extraction depends on PDF availability in Zotero

## Related

- [Claude Code](https://claude.ai/download): The AI assistant that runs this skill

## License

MIT

---

# Zotero ↔ NotebookLM Skill (Claude Code)

Bu skill, Zotero kütüphaneniz ile Google NotebookLM arasında Claude Code ve MCP kullanarak iki yönlü senkronizasyon sağlar.

## Ne Yapar

- **Zotero → NotebookLM:** Zotero koleksiyonu seç, NotebookLM defteri oluştur, tüm makaleleri kaynak olarak yükle. Anotasyonlar ayrı kaynak olarak eklenir.
- **NotebookLM → Zotero:** Deep research ile yeni makaleler bul, hem NotebookLM'e hem Zotero'ya aynı anda ekle.
- **Çıktı üret:** Zotero koleksiyonundan podcast, slayt, video, infografik, literatür haritası ve karşılaştırmalı özet üretir.
- **Opsiyonel Readwise entegrasyonu:** Highlight'larınızı deftere çekerek daha zengin bağlam sağlayın.

## Ön Koşullar

| Gereksinim | Kurulum |
|---|---|
| [Claude Code](https://claude.ai/download) | CLI veya Desktop |
| [Zotero MCP](https://github.com/54yyyu/zotero-mcp) (yazma destekli) | `uv tool install zotero-mcp-server` |
| [NotebookLM MCP](https://github.com/jacob-bd/notebooklm-mcp-cli) | `uv tool install notebooklm-mcp-cli` |
| [Zotero](https://www.zotero.org/) masaüstü uygulaması | Yerel API erişimi açık |

### MCP Yapılandırması

`~/.claude.json` dosyasındaki `"mcpServers"` altına ekleyin:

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

### NotebookLM Kimlik Doğrulama

```bash
nlm login
```

### Zotero Yerel API

Zotero'da etkinleştirin: **Düzenle → Ayarlar → Gelişmiş → Bu bilgisayardaki diğer uygulamaların Zotero ile iletişim kurmasına izin ver**

## Kurulum

```bash
mkdir -p ~/.claude/skills/zotero-notebooklm

cp SKILL.md ~/.claude/skills/zotero-notebooklm/SKILL.md
```

Veya tek komutla:

```bash
mkdir -p ~/.claude/skills/zotero-notebooklm && curl -sL https://raw.githubusercontent.com/orhoncan/zotero-notebooklm-skill/main/SKILL.md -o ~/.claude/skills/zotero-notebooklm/SKILL.md
```

Skill, Claude Code'da hemen görünür, yeniden başlatma gerekmez.

## Kullanım

### Hızlı Başlangıç

```
/zotero-notebooklm
```

Veya doğal dille:

```
Zotero'daki EconAgent koleksiyonuyla NotebookLM defteri oluştur
```

### Modlar

| Mod | Tetikleme | Davranış |
|-----|-----------|----------|
| **İnteraktif** | Koleksiyon adı verilmezse | Koleksiyonları listeler, seçim ister, çıktı seçenekleri sunar |
| **Hızlı** | Koleksiyon adı verilirse | Defter oluşturur + kaynakları yükler, durur |

### İnteraktif Komutlar

Pipeline sırasında veya sonrasında kullanılabilir. Komutlar hem Türkçe hem İngilizce çalışır ve skill, hangi dilde yazıyorsanız o dilde yanıt verir.

| Komut | İşlev |
|-------|-------|
| `listele` / `list` | Zotero koleksiyonlarını göster |
| `seç N` / `select N` | N numaralı koleksiyonu seç |
| `hepsini yükle` / `upload all` | Tüm makaleleri onay sormadan yükle |
| `podcast` | Audio Overview oluştur |
| `slayt` / `slides` | Slayt sunumu oluştur |
| `video` | Video oluştur |
| `infografik` / `infographic` | İnfografik oluştur |
| `harita` / `map` | Literatür haritası |
| `özet` / `summary` | Karşılaştırmalı özet |
| `sorgu "..."` / `query "..."` | Deftere soru sor |
| `genişlet` / `expand` | Deep research ile yeni kaynak bul |
| `readwise` | Readwise highlight'larını dahil et |
| `durum` / `status` | Çıktıların durumunu kontrol et |
| `indir` / `download` | Hazır çıktıları indir |
| `rapor` / `report` | İlerleme raporu |

## Örnekler

### Koleksiyondan defter oluştur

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

### Deep research ile genişlet

```
> genişlet

Boşluk analizi yapılıyor...
Eksik perspektifler: merkez bankası regülasyon yaklaşımları, piyasa mikroyapısı
Deep research başlatıldı (fast mode)...
Bulunan kaynaklar:
1. ECB Crypto-Assets Report - DOI: ... - Regülasyon perspektifi
2. BIS Stablecoin Paper - DOI: ... - Finansal stabilite
Hangilerini eklemek istersin? (numara veya "hepsini")
```

### İki yönlü senkronizasyon

```
> hepsini

Zotero'da kontrol ediliyor... 2 yeni kaynak
→ ECB Crypto-Assets Report: Zotero'ya eklendi, Stablecoins koleksiyonuna atandı
→ BIS Stablecoin Paper: Zotero'ya eklendi, Stablecoins koleksiyonuna atandı
NotebookLM'e yükleniyor... 2/2 tamamlandı
```

## Nasıl Çalışır

Skill iki MCP sunucusunu yönetir:

- **[54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp)**: Zotero kütüphanesine okuma/yazma erişimi (koleksiyonlar, makaleler, anotasyonlar, tam metin, DOI/URL ile ekleme)
- **[jacob-bd/notebooklm-mcp-cli](https://github.com/jacob-bd/notebooklm-mcp-cli)**: Tam NotebookLM kontrolü (defter oluştur, kaynak ekle, ses/video/slayt üret, araştır, sorgula)

Claude Code, SKILL.md dosyasını okur ve pipeline adımlarını izleyerek gerektiğinde MCP araçlarını çağırır.

## Bilinen Kısıtlar

- NotebookLM kaynak limiti: defter başına 50 (aşılırsa otomatik ikinci defter oluşturulur)
- NotebookLM oturumları ~20 dakikada sona erer, komutlar başarısız olursa `nlm login` çalıştırın
- Deep research `deep` modunda ~5 dakika sürer ve zaman aşımına uğrayabilir
- Tam metin çıkarma, Zotero'da PDF bulunmasına bağlıdır
