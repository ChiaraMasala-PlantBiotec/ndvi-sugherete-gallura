# Variazione dell'NDVI nelle sugherete tra Luras e Calangianus (2020-2025)

## In breve
Analisi della variazione dell'NDVI tra luglio 2020 e luglio 2025 nelle sugherete tra Luras e Calangianus. La mappa vettoriale delle sugherete è stata ottenuta tramite il Geoportale della Regione Sardegna (Carta dell'Uso del Suolo 2008) e le immagini satellitari (Sentinel-2 L2A), corrispondenti ad un'area di circa 66 km² (6,5 x 10,2 km), sono state scaricate tramite Copernicus Browser. Utilizzando il software QGIS è stato prima calcolato l'NDVI a luglio 2020 e luglio 2025, e poi la differenza tra i due (ΔNDVI). Per ogni sughereta sono state calcolate la variazione media e la percentuale di superficie con un forte calo (ΔNDVI < -0,15), ed è stata creata una mappa tematica con colorazione graduata in base a questa percentuale. La mappa evidenzia due piccole sugherete a ovest di Luras con circa il 10-12% della superficie in forte calo, e la grande sughereta a nord-est di Calangianus (1,9-6,6%), colpita dall'incendio del 1° agosto 2024.

## Obiettivo
Negli ultimi decenni si è verificato un forte deperimento dei boschi mediterranei di Fagaceae (querce come leccio e sughera, castagno e faggio), in cui un ruolo importante è svolto da diverse specie di Phytophthora, aggravato dal cambiamento climatico e dalle attività umane. L'obiettivo di questo esercizio è di sperimentare un flusso di lavoro GIS per individuare le aree di sughereta con un calo di vigore, da verificare in campo.

## Dati
- Copernicus Sentinel-2 L2A (2/07/2020, 11/07/2025), bande B04 (rosso) e B08 (NIR), risoluzione 10 m, nuvolosità massima 10% e area di studio controllata visivamente, senza nuvole.
- Carta dell'Uso del Suolo 2008, Regione Sardegna (classe 31122-Sugherete)
- CRS: EPSG:32632
- Sfondo: © OpenStreetMap contributors

## Metodo
1. Selezione delle sugherete (classe 31122) dalla Carta dell'Uso del Suolo 2008.
2. Riproiezione dei dati vettoriali da Monte Mario /Italy zone 1 (EPSG:3003) al sistema WGS 84 /UTM 32N (EPSG:32632), con la trasformazione "Monte Mario to WGS 84 (2)", specifica per la Sardegna.
3. Selezione di un'area di circa 66 km² su Copernicus Browser comprendente la maggior parte delle sugherete (20 poligoni).
4. Download delle immagini satellitari (Sentinel-2 L2A, bande B04 e B08) per luglio 2020 e luglio 2025.
5. Caricamento in QGIS del layer vettoriale, dei raster e dello sfondo OpenStreetMap.
6. Calcolo in QGIS con il Calcolatore raster di: NDVI per luglio 2020 e luglio 2025, e differenza di NDVI tra i due anni.
7. Statistiche zonali per ogni sughereta: variazione media e percentuale di superficie con ΔNDVI < -0,15.
8. Creazione della mappa tematica.
9. Verifica dell'anomalia principale con la serie temporale dell'NDVI su Copernicus Browser (2020-2025).

## Risultati
![Mappa sugherete Luras-Calangianus 2020-2025](mappa_calo_sugherete.png)

- L'analisi ha permesso di individuare le due sugherete con la maggiore quota di superficie in forte calo, e che richiedono una verifica in campo: la sughereta 3313 con l'11,9% di superficie in calo e la 3340 con il 10,2%. 
- Il calcolo della differenza di NDVI ha permesso di identificare sulla mappa un'area con un forte calo, caratterizzata da bordi netti, probabilmente dovuta ad un evento improvviso come un incendio o un taglio. È stata quindi fatta un'analisi temporale dell'NDVI su Copernicus Browser per controllare anche gli anni intermedi (2020-2025). La serie temporale mostra un crollo improvviso di NDVI nell'estate 2024, con diversi punti consecutivi intorno a 0,3-0,4. In particolare il crollo si è verificato tra il 31 luglio (0,68) e il 3 agosto 2024 (0,40), compatibile con l'incendio scoppiato il 1° agosto tra Calangianus e Luras, ripreso il 2 agosto, che ha bruciato circa 150 ettari di boschi, vigneti e sugherete (ANSA, 3/08/2024).

![Serie temporale NDVI 2020-2025 nell'area dell'incendio](serie_ndvi_incendio_2024.png)

- Il poligono 3366 ha circa 31 ha in forte calo (6% della sua superficie), ma è la sughereta con più ettari colpiti. L'incendio di agosto 2024 ricade in parte dentro questo poligono.

## Limiti
- **Risoluzione temporale**: l'analisi è stata fatta solo su immagini satellitari di due date (02/07/2020 e 11/07/2025). Per un'analisi più completa è necessario analizzare anche gli anni intermedi.
- **Carta dell'Uso del Suolo datata**: è stata utilizzata la Carta dell'Uso del Suolo del 2008, la più recente disponibile sul Geoportale, che potrebbe non corrispondere più alla situazione attuale.
- **Pixel misti**: con una risoluzione di 10 m, ogni pixel contiene insieme chioma, sottobosco, suolo e talvolta strade; non è possibile valutare i singoli alberi.
- **Poligoni esclusi**: due poligoni sono rimasti esclusi dall'analisi perché si trovano fuori dall'immagine satellitare scaricata.
- **Soglia**: la soglia di -0,15 è stata scelta in modo empirico; soglie diverse darebbero percentuali diverse.
- **Differenze tra le immagini**: quasi tutta l'area mostra un leggero calo dell'NDVI, dovuto probabilmente alla data più tardiva (9 giorni) e alle condizioni climatiche diverse, e non a un deperimento.
- **NDVI aspecifico**: l'NDVI non permette di distinguere la causa del calo (per esempio incendio, deperimento o taglio).
- **Rilievi in campo**: i risultati ottenuti non sono stati verificati con rilievi in campo.

## Sviluppi possibili
- **Serie temporali complete**: analizzare l'NDVI in serie temporali che comprendano anche gli anni intermedi
- **Stress idrico delle piante**: valutare il livello di stress idrico delle piante mediante appositi indici come NDMI (Normalized Difference Moisture Index). Phytophthora danneggia le radici fini e riduce l'assorbimento dell'acqua.
- **Aree bruciate**: effettuare nuovamente l'analisi escludendo le aree bruciate per monitorare solo il deperimento delle sugherete dovuto a patogeni.
- **Pendenze e ristagni**: usare il modello digitale del terreno (DTM) del Geoportale per ricavare pendenze e zone di accumulo dell'acqua. Il ristagno idrico favorisce la diffusione di Phytophthora.
- **Verifiche in campo**: effettuare rilievi in campo, in particolare nelle aree con la maggiore superficie in forte calo di NDVI, per confermare i risultati dell'analisi e pianificare interventi mirati.

## Fonti
- [ANSA - Incendio in Gallura, prosegue la bonifica ma 150 ettari in fumo (3/08/2024)](https://www.ansa.it/sardegna/notizie/2024/08/03/incendio-in-gallura-prosegue-la-bonifica-ma-150-ettari-in-fumo_5f3ed1b0-4cfd-44d4-804b-7303e71ac39b.html)

## Strumenti
QGIS · Copernicus Browser