# Panou solar pe Google Nest Hub, cu Home Assistant

Un singur card arată producția, consumul, bateria și rețeaua unui invertor, cu linii de energie animate. Folosește doar carduri native.

## Ce îți trebuie

- Home Assistant accesibil prin HTTPS cu certificat valid; altfel Nest Hub nu încarcă pagina
- un Google Nest Hub adăugat prin integrarea Google Cast
- un invertor integrat în Home Assistant, de exemplu prin SolarAssistant

## Instalare

1. Copiază `www/casa-zi.jpg` și `www/casa-noapte.jpg` în `/config/www/`. Dacă folderul `www` nu exista, repornește Home Assistant.
2. Adaugă senzorii din `2-helperi.yaml` în `configuration.yaml` și repornește Home Assistant.
3. Creează un dashboard cu adresa `panou-solar`. Adaugă un view de tip **Panel** cu adresa `nest`.
4. În view, alege **Add card > Manual** și lipește `1-card.yaml`.
5. Creează o automatizare nouă, treci la **Edit in YAML** și lipește `3-automatizare.yaml`.

## Entități de înlocuit

| În cod | Ce trebuie să fie | Unitate |
| --- | --- | --- |
| `sensor.invertor_productie` | puterea panourilor | W |
| `sensor.invertor_consum` | consumul casei | W |
| `sensor.invertor_baterie_soc` | nivelul bateriei | % |
| `sensor.invertor_baterie_putere` | puterea bateriei: plus la încărcare, minus la descărcare | W |
| `sensor.invertor_retea_putere` | puterea rețelei: plus la import, minus la export | W |
| `weather.forecast_home` | vremea | |
| `media_player.nest_hub` | Nest Hub-ul tău | |

Găsești numele lor în **Developer tools > States**.

## Dacă ceva nu merge

| Problemă | Soluție |
| --- | --- |
| O linie curge invers | senzorul tău are semnul invers: schimbă între ele `above: 10` și `below: -10` la cele două linii |
| Senzorul e în kW | înlocuiește pragurile 10 și -10 cu 0.01 și -0.01 |
| Valorile au prea multe zecimale | setează **Display precision** în setările senzorului |
| Nu ai rețea sau baterie | șterge liniile și eticheta respective |
| Nest arată pagina veche | spune „Hey Google, stop” și așteaptă un minut |
| Folosești altă imagine | modifică punctele din `points`; sunt pixeli într-o imagine de 1280 x 752 |
