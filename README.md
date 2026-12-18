# NIS Sentinel

**Verifica la sicurezza di reti e server e la collega ai requisiti di NIS2, ISO/IEC 27001, IEC 62443 e GDPR.**

Autore: **Giacomo Lensi** · versione 1.0.0 · progetto finale di un corso di cybersecurity

> **Questa è la presentazione del progetto, non il codice sorgente.** Il codice è in un repository
> privato ed è disponibile su richiesta a docenti, aziende e selezionatori: vedi [Contatti](#contatti).
> © 2026 Giacomo Lensi. Tutti i diritti riservati.

![Verifica di conformità per normativa](img/conformita.png)

*Tutte le schermate e gli esempi usano un'organizzazione, una rete e un server inventati.*

## In breve

Un'organizzazione soggetta alla NIS2 deve dimostrare che le misure di sicurezza esistono e
funzionano. Spesso però i questionari dicono una cosa e i server un'altra: il backup è dichiarato,
ma nessuno lo ha mai pianificato.

NIS Sentinel va a guardare. Analizza la rete, legge la configurazione reale dei server e confronta
quello che trova con i requisiti delle norme. Alla fine produce una relazione che spiega **che cosa
non va, dove, perché e che cosa fare**.

È un'applicazione desktop che lavora in locale: i dati raccolti restano sul computer di chi fa la
verifica.

## A chi serve

| Chi | Che cosa ottiene |
|---|---|
| Consulenti e auditor | Evidenze raccolte in modo ripetibile e una relazione da completare |
| Responsabili IT | L'elenco dei problemi per sistema, con priorità e azione suggerita |
| Direzione | Una sintesi leggibile e un piano di rimedio con scadenze proposte |
| Responsabili della conformità | Lo stato di ogni requisito e i documenti mancanti o scaduti |

## Come funziona

```mermaid
flowchart LR
    A[Autorizzazione<br>e perimetro] --> B[Raccolta<br>delle evidenze]
    B --> C[Controlli<br>tecnici]
    C --> D[Esito per<br>requisito]
    E[Documenti e<br>dichiarazioni] --> D
    F[Valutazione<br>dell'auditor] --> D
    D --> G[Relazione e<br>piano di rimedio]
```

1. **Autorizzazione.** Nessuna scansione parte senza confermare di essere autorizzati e indicare il
   riferimento dell'incarico, che resta nel registro.
2. **Raccolta.** Le evidenze arrivano dalla scansione della rete, dall'accesso SSH ai server Linux o
   da uno script di sola lettura eseguito dall'amministratore.
3. **Valutazione.** È Sentinel a calcolare gli esiti dalle evidenze: il file raccolto non può
   dichiarare superato un controllo.
4. **Conformità.** Prove tecniche, documenti, dichiarazioni e giudizio dell'auditor danno un esito
   distinto per ogni requisito.
5. **Relazione.** Il risultato si esporta in PDF o in un documento modificabile.

## Che cosa controlla

| Area | Esempi |
|---|---|
| Backup | Pianificazione, ultimo esito, destinazione, protezione dalla cancellazione, prove di ripristino |
| Accessi | Account privilegiati, politica delle password, MFA, SSH, confronto tra ruoli e permessi reali |
| Aggiornamenti | Patch in attesa, aggiornamenti automatici, sistemi fuori supporto |
| Log e rilevamento | Registrazione degli eventi, conservazione, inoltro centrale, integrità dei file |
| Configurazione | Firewall, hardening del sistema, permessi dei file critici, cifratura |
| Rete | Dispositivi, servizi esposti, segmentazione tra zone |
| Esposizione esterna | SPF, DKIM e DMARC, servizi raggiungibili da Internet, certificati TLS |

In tutto **34 controlli tecnici** e 34 voci di checklist organizzativa.

## Normative considerate

| Normativa | Requisiti | Fonte |
|---|---:|---|
| NIS2 | 119 | Misure di base ACN (determinazione 379907/2025) e D.Lgs. 138/2024 |
| ISO/IEC 27001:2022 | 118 | Punti 4-10 e 93 controlli dell'Allegato A |
| IEC 62443 | 56 | 51 requisiti di sistema della parte 3-3 e 5 requisiti organizzativi |
| GDPR | 19 | Regolamento (UE) 2016/679 |

Di ISO e IEC, protette da diritto d'autore, sono usati solo gli identificativi, con descrizioni
scritte per il progetto. Il collegamento tra controlli e requisiti è un lavoro editoriale
dell'autore, da confrontare con il testo ufficiale.

## Che cosa produce

- **Relazione di assessment** con sintesi per la direzione, rilievi per sistema e piano di rimedio:
  [estratto di esempio in PDF](esempi/relazione-estratto.pdf).
- **Rapporto per normativa**, con esito e motivo per ogni requisito.
- **34 bozze di documenti** (politiche, piani, procedure, registri) precompilate con i dati raccolti,
  da completare e approvare.
- **Esportazioni** in PDF, documento modificabile, JSON, CSV e XLSX.

![Relazione di assessment](img/relazione.png)

## Principi di progetto

- **Nessuna etichetta "sei conforme".** L'esito è per singolo requisito. Se mancano le prove, il
  programma lo dice invece di promuovere.
- **Le dichiarazioni non coprono i fatti.** Un controllo tecnico non superato resta "non conforme"
  anche se una persona lo dichiara conforme.
- **Solo difesa.** Niente exploit, prove di password o correzioni automatiche.
- **Prudenza.** La modalità predefinita non invia sonde in rete; quelle attive sono limitate nella
  velocità e nelle porte, e riservate alle reti IT.
- **Tracciabilità.** Ogni assessment registra la versione del catalogo usato e le operazioni finiscono
  in un registro con impronte concatenate.
- **Norme sotto controllo umano.** Il programma segnala novità sulle fonti ufficiali, ma non cambia
  da solo le regole di valutazione.

## Tecnologia

Python e Flask, database SQLite, interfaccia in finestra nativa, script di raccolta in shell e
PowerShell, relazioni con ReportLab e python-docx, test con pytest.

![Panoramica e avvio di un assessment](img/panoramica.png)

## Stato del progetto

| Ambito | Stato |
|---|---|
| Test automatici | 278 superati e 1 saltato, perché riservato a Linux (macOS, 18 dicembre 2026) |
| App per macOS Apple Silicon | Collaudata |
| Raccolta da server Linux | Collaudata su una macchina virtuale Ubuntu Server 26.04 |
| App per Linux | Collaudata su Kali Linux arm64 |
| Windows e Mac Intel | Codice presente, non ancora collaudato |
| Verifica esterna e reti industriali | Non ancora collaudate su sistemi reali |

### Limiti

- È un supporto al valutatore: **non rilascia certificazioni** e non sostituisce un auditor.
- Analizza porte TCP, non UDP, e non confronta i pacchetti installati con un archivio di CVE.
- I controlli tecnici valgono solo per i sistemi analizzati.
- Può dare falsi positivi e falsi negativi: ogni rilievo va confermato.

## Progetti collegati

- [HomeNet Auditor](https://github.com/lensigiacomo-lab/homenet-auditor): analisi della rete di casa o
  di un piccolo ufficio. I suoi report si importano in Sentinel.
- [NIS Risk Assessment Scripts](https://github.com/lensigiacomo-lab/nis-risk-assessment-scripts): gli
  script di raccolta per server Linux, utilizzabili anche da soli.

## Uso etico

Strumento da usare solo su sistemi e reti propri o con autorizzazione scritta del titolare.
L'accesso non autorizzato a un sistema informatico è reato (artt. 615-ter e 615-quater c.p.).

## Contatti

Per una dimostrazione, per accedere al codice o per una licenza d'uso:
[github.com/lensigiacomo-lab](https://github.com/lensigiacomo-lab).

## Diritti

© 2026 Giacomo Lensi. Tutti i diritti riservati. Testi, immagini ed esempi non possono essere
riutilizzati senza consenso scritto: vedi [LICENSE](LICENSE).
