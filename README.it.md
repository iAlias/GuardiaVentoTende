# Guardia Vento Tende

**Ritira la tenda da sole prima che il vento te la strappi.**

[![Piattaforma](https://img.shields.io/badge/piattaforma-Home%20Assistant-41bdf5)](https://www.home-assistant.io/)
[![Home Assistant Marketplace](https://img.shields.io/badge/Marketplace-custom%20repository-41BDF5)](https://www.home-assistant.io/)
[![Versione](https://img.shields.io/badge/versione-1.1.3-blue)](custom_components/guardia_vento_tende/manifest.json)
[![Licenza](https://img.shields.io/badge/licenza-MIT-green)](LICENSE)

[![Offrimi un caffè](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ialias)

🇬🇧 [Read in English](README.md)

Una tenda da sole aperta con raffiche forti è la cosa più costosa che il vento possa rompere in un
terrazzo: il braccio si piega, il telo si strappa, e la riparazione costa più di tutto l'impianto
domotico che avete intorno. Questa integrazione per Home Assistant guarda il vento sulle vostre
coordinate e accende un'allerta prima che succeda, così un'automazione può chiudere la tenda da sola.

Nessuna chiave API, nessun account, nessun sensore da comprare: i dati arrivano da
[Open-Meteo](https://open-meteo.com), che è gratuito e non chiede registrazione.

---

## Indice

- [Cosa installa](#cosa-installa)
- [Installazione](#installazione)
- [Configurazione](#configurazione)
- [Chiudere la tenda da sola](#chiudere-la-tenda-da-sola)
- [Cose da sapere prima di fidarsi](#cose-da-sapere-prima-di-fidarsi)
- [Licenza](#licenza)

---

## Cosa installa

| Entità | Tipo | Cosa mostra |
|---|---|---|
| **Velocità vento** | `sensor` | vento medio a 10 metri, in km/h |
| **Raffiche vento** | `sensor` | raffica massima corrente, in km/h |
| **Allerta vento tende** | `binary_sensor` (`safety`) | `on` quando è ora di ritirare la tenda |

Il sensore di allerta porta con sé, come attributi, tutto quello che serve a una notifica sensata:
`wind_speed_kmh`, `wind_gusts_kmh`, `threshold_kmh`, `last_update` e i contatori dell'isteresi.

### L'allerta non lampeggia

Il problema di qualunque soglia sul vento è che il vento la attraversa in continuazione: una raffica
sopra il limite e l'allerta si accende, quella dopo è sotto e si spegne, e la tenda comincia a fare
su e giù da sola. Qui l'allerta si accende solo dopo **N letture consecutive** sopra la soglia e si
spegne dopo **N letture consecutive** sotto (due e due, di serie). Sono i due parametri
`cycles_above_to_trigger` e `cycles_below_to_clear`.

---

## Installazione

### Dal Marketplace di Home Assistant (consigliato)

1. Apri **Impostazioni → Marketplace**.
2. Scegli **Add from link** in alto a destra.
3. Incolla `https://github.com/iAlias/GuardiaVentoTende` e premi **Add** (tipo **Integration**, se richiesto).
4. Apri **Guardia Vento Tende**, premi **Installa** e riavvia se richiesto.
5. **Impostazioni → Dispositivi e servizi → Aggiungi integrazione → Guardia Vento Tende**

Con Home Assistant 2026.10 o precedenti si usa HACS: **Repository personalizzati**, categoria **Integration**.

### A mano

Copia la cartella `custom_components/guardia_vento_tende` dentro la tua `config/custom_components/`,
riavvia, e aggiungi l'integrazione dall'interfaccia.

---

## Configurazione

Tutto dall'interfaccia grafica, sia alla prima installazione sia dopo (**Configura** sulla scheda
dell'integrazione).

| Opzione | Predefinito | A cosa serve |
|---|---|---|
| `threshold_kmh` | `35` | La soglia di vento oltre la quale scatta l'allerta |
| `scan_interval` | `300` | Ogni quanti secondi controllare il vento |
| `use_home_coordinates` | attivo | Usa la posizione di casa configurata in Home Assistant |
| `latitude` / `longitude` | — | Coordinate manuali, se non vuoi quelle di casa |
| `cycles_above_to_trigger` | `2` | Letture consecutive sopra soglia prima di dare l'allerta |
| `cycles_below_to_clear` | `2` | Letture consecutive sotto soglia prima di toglierla |

**Che soglia mettere?** I produttori di tende da sole indicano in genere una resistenza tra i 20 e i
40 km/h a seconda della classe di vento della tenda: cerca la classe della tua (spesso è nel libretto
o sull'etichetta del braccio) e stai sotto di qualche km/h. Se non la trovi, 35 km/h è un compromesso
prudente, 25 se la tenda è grande o esposta.

### Servizio

`guardia_vento_tende.aggiorna_dati` forza una lettura immediata, senza aspettare il prossimo giro.

---

## Chiudere la tenda da sola

Nel repository c'è già una **blueprint** pronta: notifica e chiude la tenda quando scatta l'allerta.

1. Copia `blueprints/automation/guardia_vento_tende/guardia_vento.yaml` in
   `config/blueprints/automation/`, oppure importala dall'interfaccia
2. **Impostazioni → Automazioni → Crea automazione → Da blueprint → Guardia Vento**
3. Scegli il sensore di allerta, la tenda (`cover`) da ritirare e il testo della notifica

Se preferisci scrivertela a mano:

```yaml
automation:
  - alias: "Ritira la tenda col vento"
    trigger:
      - platform: state
        entity_id: binary_sensor.allerta_vento_tende
        to: "on"
    action:
      - service: cover.close_cover
        target:
          entity_id: cover.tenda_terrazzo
      - service: notify.mobile_app_telefono
        data:
          title: "Allerta vento"
          message: >-
            Vento a {{ state_attr('binary_sensor.allerta_vento_tende', 'wind_speed_kmh') }} km/h
            (raffiche {{ state_attr('binary_sensor.allerta_vento_tende', 'wind_gusts_kmh') }}).
            Tenda ritirata.
```

---

## Cose da sapere prima di fidarsi

- **Questo non è un anemometro.** I dati sono una previsione modellata sulla vostra zona, non una
  misura sul vostro terrazzo: possono sbagliare di parecchio in montagna, fra i palazzi o vicino al
  mare. Se la tenda è grande o costosa, un sensore di vento cablato resta la protezione vera; questa
  integrazione è il secondo livello, quello che costa zero.
- **L'allerta guarda il vento medio, non la raffica.** La raffica è comunque disponibile come
  attributo, quindi se vuoi essere più prudente puoi scrivere un'automazione che scatta anche su
  `wind_gusts_kmh`.
- **Serve la rete.** Se Home Assistant non raggiunge Internet, il dato resta l'ultimo letto: tienine
  conto se costruisci automazioni che aprono la tenda, non solo che la chiudono.

---

## Licenza

[MIT](LICENSE). Dati meteo di [Open-Meteo](https://open-meteo.com), licenza CC BY 4.0.
