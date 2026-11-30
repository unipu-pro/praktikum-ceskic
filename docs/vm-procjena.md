# Procjena VM-a za statičnu stranicu

Sve cijene su u USD, on-demand, Linux, 730 sati mjesečno.

## Zahtjevi

Klijent ima Next.js stranicu koja je statički exportana, znači samo HTML, CSS, JS i mediji. Na VM-u vrti samo nginx koji šalje gotove datoteke. Stranica ima do 20 stranica, 1,4 GB videa koji se streama u 1080p (oko 5 Mbit/s po gledatelju) i 600 MB slika. Sadržaj se ne mijenja. Dnevno dođe najviše 100 ljudi, svi iz New Yorka, a u špici ih je 20 istovremeno. Jedan VM, bez CDN-a i load balancera, regija što bliže Zagrebu, dakle Milano. Druga opcija je da se videi ugrade s YouTubea.

## Procjena resursa

| Resurs | Račun | Procjena |
|---|---|---|
| Disk | Debian oko 3 GB + 1,4 GB videa + 0,6 GB slika = oko 5 GB | 20 GB (10 GB bi bilo dovoljno, ali ostaje mjesta za logove i nadogradnje) |
| Vršna propusnost | 20 korisnika × 5 Mbit/s | 100 Mbit/s |
| Odlazni promet, streaming | 100 korisnika × 2 GB × 30 dana | 6 000 GB (oko 5 590 GiB) |
| Odlazni promet, YouTube embed | 100 korisnika × 0,6 GB × 30 dana | 1 800 GB (oko 1 680 GiB) |
| vCPU | nginx samo šalje datoteke, a 100 Mbit/s nije puno prometa | 1 vCPU ili shared-core |
| RAM | OS i nginx troše manje od 0,5 GB; s 2 GB većina sadržaja stane u page cache | 1 do 2 GB |

Za promet sam uzeo najgori slučaj: svaki korisnik jednom pogleda sve stranice i sve videe, znači povuče cijeli sadržaj. To je 2 GB sa streamingom i 0,6 GB s YouTubeom.

Brza provjera jedinica: 1,4 GB × 8 000 = 11 200 Mbit, a 11 200 / 5 Mbit/s = 2 240 s. To je oko 37 minuta videa, što ima smisla.

## GCP: europe-west8 (Milano)

U kalkulatoru sam stavio Debian, Regular (on-demand), seriju E2, 24 sata 7 dana u tjednu i 20 GB balanced persistent diska. Promet sam dodao posebno kao Networking, Data Transfer, Standard tier, 5 588 GiB iz Milana.

| Tip | vCPU | RAM | Napomena |
|---|---|---|---|
| e2-micro | 2 shared (trajno 12,5 %) | 1 GB | CPU-a ima dosta, ali par na AWS-u nema dovoljnu propusnost |
| e2-small | 2 shared (trajno 25 %) | 2 GB | ovaj sam uzeo |
| e2-medium | 2 shared (trajno 50 %) | 4 GB | nepotrebno, ni CPU ni RAM nisu problem |

Manji nisam uzeo jer t3.micro na AWS-u ima baznu propusnost oko 64 Mbit/s, a meni treba 100. Htio sam da oba VM-a budu istog ranga pa sam na oba uzeo "small". Uz to s 1 GB RAM-a sadržaj ne stane u cache. Veći nema smisla jer nginx za statične datoteke skoro ne troši CPU, a shared-core može kratko skočiti na puna 2 vCPU-a kad zatreba.

Standard tier je jeftiniji od Premiuma. Premium bi vozio promet Googleovom mrežom skoro do New Yorka pa bi bio malo brži, ali je skuplji po GB.

## AWS: eu-south-1 (Milano)

Linux, constant usage 730 h, On-Demand, EBS gp3 20 GB, 6 000 GB odlaznog prometa na internet.

| Tip | vCPU | RAM | Bazna propusnost | Odluka |
|---|---|---|---|---|
| t3.micro | 2 | 1 GiB | oko 64 Mbit/s | premalo za 100 Mbit/s |
| t3.small | 2 | 2 GiB | oko 128 Mbit/s | ovaj sam uzeo |

t3.small ima isto vCPU-a i RAM-a kao e2-small. "Up to 5 Gigabit" iz opisa je samo burst, a bazna propusnost je oko 128 Mbit/s ([EC2 dokumentacija](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html#gp_network)). To je iznad mojih 100 Mbit/s pa je dovoljno.

## Usporedba

| | GCP | AWS |
|---|---|---|
| Tip VM-a | e2-small (2 vCPU shared, 2 GB) | t3.small (2 vCPU, 2 GiB) |
| VM | $16,51 s diskom | $0,0240/h × 730 = $17,52 |
| Disk 20 GB | uračunat u VM | oko $1,9 (gp3) |
| Promet, streaming | (5 588 − 200 GiB besplatno) × $0,085 ≈ $458 | oko $540 |
| Promet, YouTube embed | (1 680 − 200) × $0,085 ≈ $126 | oko $155 |
| Ukupno, streaming | ≈ $474 | $559,37 (iz kalkulatora) |
| Ukupno, YouTube embed | ≈ $142 | ≈ $175 |

Izračuni:

- GCP: https://cloud.google.com/products/calculator?dl=CjhDaVF3TUdRMU9UTmpZUzB6WmpNeExUUTVOVGd0T0RabE1DMHhNVE5qTjJWa1ptUmxOemtRQVE9PRAOGiQwN0ZBQTJEQy01RjkyLTQ5ODQtOEU2OS04RjEwRTU1NEYwODA
- AWS: https://calculator.aws/#/estimate?id=0cd0d93a91cbb2b1ee4796838a3bc8a9d81a3e98

## Pitanja

### 1. Koja je stavka najskuplja i što bi bilo s 1 000 korisnika dnevno?

Promet, i to daleko. Na GCP-u je oko $458, a sam VM košta $16,51, dakle skoro 28 puta više. Na AWS-u je slično, oko $540 prema $17,52. Da dolazi 1 000 ljudi dnevno, promet bi narastao na oko 60 TB mjesečno, što je negdje $4 000 do $5 000. U špici bi bilo oko 200 gledatelja, odnosno 1 Gbit/s, a to mali burstable VM ne može izdržati. Tada ne bih uzimao veći VM, nego CDN ili neku video platformu.

### 2. Korisnici su u New Yorku, a VM u Milanu. Smeta li to?

Latencija između Milana i New Yorka je oko 90 do 110 ms. Video se bufferira pa se to osjeti samo kad se pokrene ili premota. Kod učitavanja stranice je gore jer se čeka na svaki round trip: DNS, TCP, TLS, HTML, pa CSS, JS i slike. Stranica bi se učitavala možda pola sekunde sporije. Klijentu bih predložio regiju u SAD-u, recimo us-east4 u Virginiji, koja je obično i jeftinija. Europa bi imala smisla samo ako podaci moraju ostati u EU ili ako je ostatak infrastrukture ionako ovdje. Za javnu statičnu stranicu to nije neki jak razlog.

### 3. Što se mijenja s YouTube embedom?

Promet padne za oko 70 %, na GCP-u s $458 na $126, a na AWS-u s oko $540 na oko $155. Ukupno to je oko $142 na GCP-u i oko $175 na AWS-u. Na disku ostane samo 0,6 GB sadržaja, a VM može na najmanji tip (e2-micro, t3.micro) jer više ne šalje video. Klijent zato gubi kontrolu nad videima. YouTube pokazuje reklame i svoje preporuke, stavlja kolačiće pa treba GDPR privola, a statistika gledanja više nije njegova. I ovisi o tome što YouTube odluči sutra.
