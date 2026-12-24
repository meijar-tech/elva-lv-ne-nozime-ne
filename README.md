# elva.lv sīkdatņu pārbaude

Vietnē elva.lv LinkedIn mārketinga sīkdatnes pārlūkos Chrome un Chromium tiek saglabātas arī tad, ja apmeklētājs tās ir noraidījis. Pēc atteikuma nedarbojas arī e-veikals un vakances video.

Pārbaude veikta 2026. gada 24. decembrī pārlūkos Chrome for Testing 161, Chromium un WebKit. Tā ir neatkarīga pārbaude, kas nav saistīta ar ELVA.

## LinkedIn sīkdatnes pēc atteikuma

Pārbaudē sīkdatņu paziņojumā tika izvēlēts "Lietojiet tikai nepieciešamos sīkfailus". Vietne atteikumu reģistrēja kā `marketing:false`. Pārlūkā tomēr ir LinkedIn sīkdatnes `bcookie`, `lidc` un `li_gc`.

![Chrome DevTools sīkdatņu saraksts pēc atteikuma: redzamas bcookie, li_gc un lidc, bet CookieConsent vērtībā ir marketing:false](atteli/devtools-sikdatnes.png)

*Chrome DevTools cilne Application pēc atteikuma un lapas pārlādēšanas.*

ELVA sīkdatņu paziņojumā `bcookie` un `lidc` ir sadaļā "Mārketings".

![elva.lv sīkdatņu paziņojuma sadaļa Mārketings, kurā zem LinkedIn norādītas bcookie un lidc](atteli/pazinojums-linkedin.png)

Parastā Chrome logā sīkdatnes parādās jau pirms apmeklētāja izvēles. Pēc atteikuma LinkedIn saņem arī apmeklētās lapas adresi un, ja sīkdatnes ir saglabātas, to identifikatorus. Tas rada e-privātuma un VDAR prasību pārkāpuma risku.

Arī Metricool kods pēc atteikuma ielādējas un saņem lapas adresi. Metricool sīkdatnes netika atrastas, tāpēc šis gadījums ir mazāk skaidrs.

### Cēlonis un labojums

Facebook kods lapā ir atzīmēts tā, lai tas gaidītu piekrišanu. LinkedIn un Metricool kodam šādas atzīmes nav.

```html
<!-- Facebook -->
<script type="text/plain" data-cookieconsent="marketing">

<!-- LinkedIn -->
<script type="text/javascript">
```

LinkedIn un Metricool kodam jāpievieno tāda pati atzīme kā Facebook kodam.

## E-veikals un vakances video

Pēc atteikuma [e-veikala lapā](https://www.elva.lv/pirkt/) nav preču, un lapa nepaskaidro, kāpēc.

| Pēc atteikuma | Pēc visu sīkdatņu atļaušanas |
| --- | --- |
| ![E-veikala lapa bez precēm](atteli/e-veikals-pec-atteikuma.png) | ![E-veikala lapa ar licencēm un cenām](atteli/e-veikals-pec-atlausanas.png) |

[Vakances lapā](https://www.elva.lv/karjera/mi-risinajumu-attistitajs-a) pēc atteikuma nereaģē video atskaņošanas poga.

Iespējamais cēlonis ir Cookiebot automātiskā bloķēšana. Tā aptur veikala (Ecwid) kodu un failu `youtube.js`. Šajā failā ir arī paziņojums, ka video skatīšanai vajadzīga piekrišana, tāpēc apmeklētājs to neredz.

Failam `youtube.js` var pievienot atzīmi `data-cookieconsent="ignore"`, jo YouTube atskaņotāju tas ielādē tikai pēc piekrišanas. E-veikala lapā jārāda paskaidrojums ar piekrišanas pogu.

## Privātuma politikas 6.1. punkts

[Privātuma politikā](https://www.elva.lv/privatuma-atruna/) teikts, ka piekrišana sīkdatnēm uzskatāma par sniegtu, ja apmeklētājs turpina lietot mājaslapu. Piekrišanai jābūt aktīvai izvēlei, tāpēc šis punkts jāpārskata.

## Kā atkārtot pārbaudi

1. Atveriet elva.lv jaunā Chrome profilā. Inkognito logs neder, jo tas pēc noklusējuma bloķē trešo pušu sīkdatnes.
2. Izvēlieties "Lietojiet tikai nepieciešamos sīkfailus".
3. Atveriet DevTools ar F12 vai Cmd+Option+I.
4. Cilnē **Application** atveriet **Cookies** un izvēlieties `https://www.elva.lv`.

## Pārbaudes apjoms

Katrā reizē izmantots tukšs pārlūka profils bez paplašinājumiem.

| Pārbaude | Rezultāts |
| --- | --- |
| LinkedIn kods bloķēts līdz atteikumam, pēc tam atļauts (Chrome un Chromium) | Sīkdatnes saglabātas 5 no 5 reizēm |
| E-veikals pēc atteikuma | Tukšs 5 no 5 reizēm |
| E-veikals pēc visu sīkdatņu atļaušanas | Saturs redzams 3 no 3 reizēm |
| Video pēc atteikuma | Neatskaņojas 6 no 6 reizēm |
| Video pēc visu sīkdatņu atļaušanas (Chrome un Chromium) | Atskaņojas 4 no 5 reizēm |

E-veikals un video pārbaudīti arī WebKit, Safari pārlūkprogrammas dzinējā. WebKit LinkedIn sīkdatnes nesaglabāja, un video tajā neatskaņojās arī pēc visu sīkdatņu atļaušanas. Pati Safari pārlūkprogramma nav pārbaudīta.

Pārbaudītas tikai publiski pieejamas lapas. Šis nav juridisks atzinums. Par pārkāpumu var lemt Datu valsts inspekcija vai tiesa.

Ja kāds punkts ir novērsts vai neprecīzs, izveidojiet pieteikumu sadaļā [Issues](https://github.com/meijar-tech/elva-lv-ne-nozime-ne/issues).
