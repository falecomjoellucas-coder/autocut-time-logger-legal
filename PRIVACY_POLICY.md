# Privacy Policy / Política de Privacidade — Autocut Time Logger

**Effective Date / Data de Vigência:** December 1, 2026 / 1º de dezembro de 2026  
**Plugin:** Autocut Time Logger — UXP Plugin for Adobe Premiere (Premiere Pro 25.6+)  
**Plugin ID:** `74b7f7d1`  
**Developer / Desenvolvedor:** Joel Lucas Moura  
**Support Email / E-mail de Suporte:** [falecomjoellucas@gmail.com](mailto:falecomjoellucas@gmail.com)

---

## English (EN)

### 1. Overview
**Autocut Time Logger** ("the Plugin") is a 100% local, offline **UXP Plugin for Adobe Premiere** (compatible with **Premiere Pro 25.6** and later on Windows and macOS), developed by Joel Lucas Moura.

The Plugin **does not collect, store, transmit, sell, or share** any personal data, media files, transcripts, project timelines, or usage telemetry. All timecode parsing, file reading, and timeline operations run exclusively on your local machine inside Adobe Premiere's UXP sandbox with **zero background network calls**.

### 2. Payments & Subscription — Three Independent Layers
Autocut Time Logger is distributed as a recurring subscription through the **Adobe Creative Cloud Marketplace**. Data handling during purchase and licensing is separated into three independent layers:

1. **Adobe Creative Cloud Marketplace (Adobe Inc.):**
   - Manages your Adobe ID account, plugin installation, automatic updates, and native subscription entitlement validation via the *Adobe Creative Cloud Desktop* application.
   - Governed by Adobe's Privacy Policy: https://www.adobe.com/privacy/policy.html
2. **Merchant of Record & Payments (FastSpring / Authorized Partners):**
   - Processes checkout, credit card / payment methods, invoicing, global taxes / VAT, recurring renewals, cancellations, and refunds.
   - Governed by FastSpring's Privacy Policy: https://fastspring.com/privacy/
3. **Developer (Joel Lucas Moura):**
   - **Never receives, accesses, processes, or stores** your credit card numbers, banking credentials, or sensitive billing details.
   - Only receives aggregated, non-sensitive payout/sales reports provided by the Marketplace and emails you voluntarily send to support (`falecomjoellucas@gmail.com`).

### 3. Permissions Declared in `manifest.json` and Local Data
To operate strictly offline inside Adobe Premiere, the Plugin declares only the minimum required UXP permissions:
- **`localFileSystem: "request"`:** Used exclusively when you click **Import File** or drag and drop a file (`.json`, `.srt`, `.vtt`, `.csv`, `.tsv`, `.txt`, `.docx`, `.doc`, `.rtf`, `.pdf`, `.md`). Access is granted strictly per file through your operating system's native picker. Files are read locally in memory and never uploaded anywhere.
- **`clipboard: "readAndWrite"`:** Used exclusively when you click **Paste Clipboard** or paste text into the Bulk Paste drawer or timecode visors. Clipboard contents stay in local memory.
- **Host API (`premierepro`):** Used locally to read Source Monitor clip metadata (name, frame rate, start timecode, In/Out points) and insert cuts and sequence markers into your active timeline sequence.
- **Local Storage (`localStorage`, key `autocuttimelogger.state.v1`):** Stores only your active cut list, labels, `REL`/`ABS` reference preference, and manual start timecode override locally on your device so your session survives Adobe Premiere restarts. Click **Clear** or uninstall the Plugin to remove this local data at any time.

### 4. External Links
The Plugin footer contains an optional link to the developer's profile/support page. Clicking it opens your system browser outside Adobe Premiere. No background network requests are ever made by the Plugin.

### 5. Legal Compliance (LGPD, Marco Civil da Internet & GDPR)
This Privacy Policy complies with the Brazilian General Data Protection Law (**LGPD — Law No. 13.709/2018**), the Brazilian Internet Civil Framework (**Marco Civil da Internet — Law No. 12.965/2014**), and the European Union General Data Protection Regulation (**GDPR — Regulation (EU) 2016/679**). Because the Plugin collects no personal data, there is no profiling, tracking, or automated decision-making. For any data rights request regarding support emails you sent us, contact `falecomjoellucas@gmail.com`.

---

## Português (PT-BR)

### 1. Visão Geral
O **Autocut Time Logger** ("o Plugin") é um **UXP Plugin for Adobe Premiere** (compatível com **Premiere Pro 25.6** e versões posteriores no Windows e macOS), desenvolvido por Joel Lucas Moura para rodar **100% offline e localmente**.

O Plugin **não coleta, não armazena em servidores, não transmite, não vende e não compartilha** dados pessoais, arquivos de mídia, transcrições, projetos ou telemetria de uso. Todo o processamento ocorre localmente no seu computador dentro do ambiente UXP do Adobe Premiere, sem chamadas de rede em segundo plano.

### 2. Pagamentos e Assinatura — Três Camadas Independentes
O Autocut Time Logger é distribuído como assinatura recorrente pelo **Adobe Creative Cloud Marketplace**. O tratamento de dados na compra e licenciamento é dividido em três camadas independentes:

1. **Adobe Creative Cloud Marketplace (Adobe Inc.):**
   - Gerencia sua conta Adobe ID, instalação do plugin, atualizações e validação nativa da assinatura pelo aplicativo *Adobe Creative Cloud Desktop*.
   - Política de Privacidade da Adobe: https://www.adobe.com/br/privacy/policy.html
2. **Merchant of Record e Pagamentos (FastSpring / Parceiros Autorizados):**
   - Processa checkout, cartão de crédito e meios de pagamento, faturamento, impostos globais/VAT, renovações recorrentes, cancelamentos e reembolsos.
   - Política de Privacidade da FastSpring: https://fastspring.com/privacy/
3. **Desenvolvedor (Joel Lucas Moura):**
   - **Nunca recebe, acessa, processa ou armazena** dados de cartão de crédito ou informações financeiras sensíveis.
   - Acessa apenas relatórios agregados não sensíveis de repasse do Marketplace e os e-mails enviados voluntariamente ao suporte (`falecomjoellucas@gmail.com`).

### 3. Permissões Declaradas no `manifest.json` e Dados Locais
Para operar localmente no Adobe Premiere, o Plugin solicita apenas as permissões mínimas do UXP:
- **`localFileSystem: "request"`:** Usada exclusivamente quando você clica em **Import File** ou arrasta um arquivo (`.json`, `.srt`, `.vtt`, `.csv`, `.tsv`, `.txt`, `.docx`, `.doc`, `.rtf`, `.pdf`, `.md`). O acesso ocorre apenas para o arquivo selecionado manualmente no seletor nativo do sistema operacional; nada é enviado para fora do computador.
- **`clipboard: "readAndWrite"`:** Usada exclusivamente quando você clica em **Paste Clipboard** ou cola textos na gaveta Bulk Paste ou nos visores de timecode.
- **API Nativa (`premierepro`):** Usada localmente para ler metadados do clipe no Monitor de Source (nome, FPS, timecode inicial, marcas In/Out) e inserir cortes e marcadores na sequência ativa.
- **Armazenamento Local (`localStorage`, chave `autocuttimelogger.state.v1`):** Salva apenas sua lista de cortes, descrições, modo `REL`/`ABS` e ajuste manual de `START` localmente no seu disco para preservar a sessão ao reiniciar o Adobe Premiere. Você pode apagar esses dados a qualquer momento clicando em **Clear** ou desinstalando o Plugin.

### 4. Links Externos
O rodapé do Plugin contém um link opcional para a página do desenvolvedor/suporte, que abre no navegador padrão fora do Adobe Premiere. O Plugin não realiza requisições de rede em segundo plano.

### 5. Conformidade Legal (LGPD, Marco Civil da Internet e GDPR)
Esta Política atende à Lei Geral de Proteção de Dados (**LGPD — Lei nº 13.709/2018**), ao **Marco Civil da Internet (Lei nº 12.965/2014)** e ao **GDPR (Regulamento UE 2016/679)**. Como o Plugin não coleta dados pessoais, não há rastreamento nem criação de perfis. Para solicitações relacionadas a e-mails enviados ao suporte, escreva para `falecomjoellucas@gmail.com`.
