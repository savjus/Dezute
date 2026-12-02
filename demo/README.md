# M5Stack Basic demonstracija

Reikia tik M5Stack Basic su integruotu ekranu ir A/B/C mygtukais, USB duomenų laido ir Wi-Fi. Jokių papildomų jutiklių, klaviatūros ar servo nereikia. Užraktas, durelės ir siuntos artumo jutiklis yra **imituojami**; ši programa nevaldo tikro užrakto ir nematuoja atstumo.

## Paleidimas

1. Iš `demo` aplanko nukopijuok `secrets.example.yaml` į `esphome/secrets.yaml`. Šablonas laikomas už `esphome/`, kad ESPHome dashboard'as jo nepalaikytų įrenginio konfigūracija. Įrašyk Wi-Fi ir atsarginio prieigos taško slaptažodžius; API raktą sugeneruok `openssl rand -base64 32`. Tas pats API raktas šifruoja ESPHome API ir OTA atnaujinimus. Nenaudok pavyzdinių reikšmių.
2. Tame pačiame aplanke paleisk `docker compose up -d`. Home Assistant pasiekiamas `http://localhost:8124`, ESPHome Device Builder – `http://localhost:6053`. MQTT ir WebSocket prievadai yra 1884 ir 9002; brokeris skirtas tik patikimam vietiniam tinklui. `TZ` galima nustatyti `.env` faile.
3. ESPHome atidaryk `siuntu-dezute-demo.yaml` ir pasirink **Install → Plug into this computer**. Pirmą kartą prijunk M5Stack USB duomenų laidu ir pasirink jo prievadą.
4. Home Assistant užbaik pradinę sąranką, pridėk ESPHome įrenginį ir jo integracijoje įjunk leidimą vykdyti Home Assistant veiksmus. Jei automatinis aptikimas neveikia (ypač naudojant Docker bridge tinklą), pridėk ESPHome integraciją rankiniu būdu, įvesdamas M5Stack IP adresą ir API raktą. ESPHome ir Home Assistant turi pasiekti įrenginį vietiniame tinkle.

## Bandymas

1. Skydelyje **Siuntu dezute demo** sugeneruok kodą. Jis galioja 5 minutes ir naudojamas tik vieną kartą; po 3 neteisingų bandymų įvestis blokuojama 5 minutėms.
2. Įvesk penkiaženklį kodą kaip sename mygtukiniame telefone: A perjungia `0 → 1 → 2 → 3`, B – `4 → 5 → 6`, C – `7 → 8 → 9`. Pavyzdžiui, keturi greiti A paspaudimai parenka `3`. Palauk 1,2 sekundės arba paspausk kitą mygtuką, kad patvirtintum skaitmenį; norint pakartoti tos pačios grupės skaitmenį, būtina palaukti. Patvirtinus penktą skaitmenį kodas siunčiamas automatiškai. Ilgai laikant C įvestis išvaloma; po 30 sekundžių neveikimo ji taip pat išvaloma.
3. Patvirtinus kodą skydelyje įjunk **Atidaryti dureles** per 30 sekundžių. Įjunk arba išjunk **Siunta aptikta**, tada išjunk **Atidaryti dureles**. Dėžutė imituojamai užsirakina ir pateikia pristatymo pranešimą bei turinio būseną. Jei durelės neatidaromos laiku, ji vėl užsirakina.
4. Atidarius imituojamas dureles be kodo gaunamas įspėjimas. Užrakto, durelių ir siuntos būsenos skydelyje nėra fizinių jutiklių matavimai.

Demonstracija turi atskirus konteinerius, tinklą, konfigūraciją ir duomenis nuo `production`. ESPHome įrenginį ir demo skydelį būtina naudoti su demo Home Assistant, nes kodas tikrinamas jame.
