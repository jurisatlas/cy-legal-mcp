[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | [Ελληνικά](README.el.md) | **Türkçe**

# Yapay Zeka Asistanınız için Resmi Mevzuat ve İçtihat Araştırması — Kıbrıs (`cy-legal-mcp`)

Bu ücretsiz ve salt okunur Model Context Protocol (MCP) sunucusu, kullandığınız yapay zeka uygulamasını (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) **Kıbrıs** resmi mevzuat veritabanlarına ve tüm yargı kademelerindeki mahkeme kararlarına (ilk derece / kaza mahkemeleri, istinaf mahkemesi ve yüksek / anayasa mahkemeleri) doğrudan bağlar.

**Ücretsiz & Açık Kaynak (MIT) · Resmi Portallarda Salt Okunur · API Anahtarı Yok · Kişisel Dosyalara Dokunmaz · 1 Tıkla Kaldırma**

---

## Kolay Kurulum (Kodlama ve ZIP Gerektirmez)

> [!TIP]
> **Tek Dosyadan Otomatik Kurulum (ZIP Çıkarma Gerektirmez):** Aşağıdaki tek dosyayı indirip çift tıklamanız yeterlidir — gerekli tüm dosyaları GitHub üzerinden arka planda otomatik olarak indirir ve görsel kurulum penceresini açar. İsterseniz tam ZIP paketini de (`<> Code` → `Download ZIP`) indirebilirsiniz.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/cy-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/cy-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Birden fazla ülkeyi tek seferde kurmak mı istiyorsunuz? **[Birleşik Çoklu Ülke Kurulum Aracını (jurisatlas/cli)](https://github.com/jurisatlas/cli)** veya **[birleşik sunucuyu (jurisatlas-mcp)](https://github.com/jurisatlas/jurisatlas-mcp)** kullanın.

1. **1 Dosya İndirin:** Yukarıdaki Windows (`.bat`) veya macOS (`.command`) bağlantısına tıklayın (veya isteğe bağlı tam ZIP arşivini indirin).
2. **Çift Tıklayıp Başlatın:** Başlatıcı gerekli tüm güncel dosyaları GitHub'dan arka planda otomatik indirir ve görsel kurulum sihirbazını açar.
3. **Yapay Zeka Uygulamalarınızı Bağlayın:** Otomatik algılanan uygulamalarınızı (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) kontrol edin, **Install to Selected AI Clients** butonuna tıklayın ve uygulamanızı yeniden başlatın.

**ChatGPT Desktop / Web & Claude Web Notu:** Bu uygulamalar yerel JSON dosyası yerine canlı HTTPS MCP URL'si (`--transport streamable-http`, aşağıya bakın) kullanır.

### MCP Bağlantısı veya JSON ile Kurulum

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `cy-legal-mcp` via `https://github.com/jurisatlas/cy-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `cy-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Windows SmartScreen veya macOS Gatekeeper uyarısı mı görüyorsunuz? (Normal & Güvenli)</b></summary>

- **Windows (SmartScreen):** **Ek bilgi (More info)** → **Yine de çalıştır (Run anyway)** seçeneğine tıklayın.
- **macOS (Gatekeeper / Sequoia):** **Sistem Ayarları → Gizlilik ve Güvenlik** bölümüne gidin, aşağı kaydırın ve **Yine de Aç (Open Anyway)** butonuna tıklayın.
- *Bu uyarı neden çıkar?* Ticari imzası olmayan açık kaynaklı kurulum betikleri işletim sistemi tarafından standart olarak uyarılır. Tüm kaynak kod açık ve denetlenebilir durumdadır.

</details>

**Güvenlik & 1 Tıkla Kaldırma:** Yalnızca kamuya açık resmi hukuk portallarında salt okunur çalışır; kişisel belgelerinize kesinlikle erişmez. Tamamen kaldırmak için kurulum aracını tekrar açıp **Uninstall / Remove** butonuna basmanız yeterlidir.

---

## Hemen Deneyin: Kopyala-Yapıştır 3 Örnek İstem

1. > `ECLI:CY:AD:2024:10 or Cap. 149` atfını Kıbrıs resmi kayıtlarında doğrula, resmi kaynak eşleşmesi olup olmadığını belirt ve temel kuralı özetle.
2. > Kıbrıs hukukunda belirli bir uyuşmazlık hakkında yürürlükteki mevzuatı ve güncel yargı kararlarını resmi bağlantılarla araştır.
3. > Kıbrıs yargı teşkilatının 3 kademeli yapısını özetle ve istinaf aşamasından güncel kararlar getir.

---

## Yargı Kademeleri ve Resmi Kaynaklar

| Yargı Kademesi | Kapsanan Mahkemeler |
|:---|:---|
| **1. Derece (İlk Derece / Kaza Mahkemeleri)** | Επαρχιακά Δικαστήρια (6 District Courts: Nicosia, Limassol, Larnaca, Paphos, Famagusta, Kyrenia), Διοικητικό Δικαστήριο, Εμπορικό Δικαστήριο & Δικαστήριο Εργατικών Διαφορών |
| **2. Derece (İstinaf Mahkemesi)** | Εφετείο Κύπρου (Court of Appeal of Cyprus — Civil, Criminal & Administrative Appeals) |
| **3. Derece (Yüksek Mahkeme ve Yüksek Anayasa Mahkemesi)** | Ανώτατο Συνταγματικό Δικαστήριο (Supreme Constitutional Court) & Ανώτατο Δικαστήριο Κύπρου (Supreme Court of Cyprus) |

- **CyLaw - Cyprus Bar Association Official Legal Portal (cylaw.org):** [https://www.cylaw.org](https://www.cylaw.org) (`cylaw.org`, `mof.gov.cy`)
- **CyLaw Open Legal Database (cylaw.org — District Courts, Administrative Court, Court of Appeal & Supreme Courts):** [https://www.cylaw.org](https://www.cylaw.org) (`cylaw.org`, `supremecourt.gov.cy`)

---

<details>
<summary><b>Geliştiriciler için Teknik Referans (6 MCP Aracı, 3 İstem, uvx, Manuel JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Cyprus. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Cyprus, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Court of Appeal of Cyprus (Εφετείο Κύπρου), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Cyprus. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Cyprus citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/cy-legal-mcp/archive/refs/heads/main.zip cy-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/cy-legal-mcp/archive/refs/heads/main.zip cy-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "cy-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/cy-legal-mcp/archive/refs/heads/main.zip",
        "cy-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "cy-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/cy-legal-mcp/archive/refs/heads/main.zip",
        "cy-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Hukuki Danışmanlık Değildir:** JurisAtlas yalnızca araştırma destek aracıdır. Mevzuat ve kararları mutlaka resmi gazetelerden ve mahkeme kayıtlarından teyit edin. Yalnızca `VERIFIED_OFFICIAL_RECORD` resmi API doğrulamasıdır; `UNCONFIRMED_WEB_MATCH` manuel kontrol gerektirir. ([MIT License](../LICENSE))
