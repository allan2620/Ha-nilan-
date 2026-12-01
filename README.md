# Nilan Control Pro v1.0.0

Dansk dashboard til eksisterende Nilan CTS602 integration. Ingen direkte RS485 adgang eller Nilan cloud.

## Installation
Tilføj https://github.com/allan2620/Ha-nilan- som brugerdefineret repository i HACS (Dashboard). Hent standardgrenen main og genindlæs browseren. Tilføj et manuelt kort:

```yaml
type: custom:nilan-control-pro
```

Brug kortets visuelle editor til at vælge entiteter. Automatisk genkendelse bruger entydige Nilan-navne; manglende værdier vises som Ikke valgt. Elpris og solproduktion vælges manuelt. Tryk på målinger for Home Assistants historik. Ventilatoranimation viser valgt drift, ikke målt luftflow.

## Sidepanel
Opret et nyt dashboard under Indstillinger > Dashboards, vælg Vis i sidepanel, og tilføj kortet.

## Fjernadgang
Brug Home Assistant Cloud eller en VPN som Tailscale. Kortet bruger eksisterende Home Assistant-login. Ingen portåbning nødvendig.

## Test
Kontrollér sensorer og enheder. Ændr temperatur et enkelt trin, kontrollér fysisk panel, og gendan værdien. Test ventilationstrin og gendan. Test utilgængelige entiteter og fjernadgang. Ingen automatisk fugt- eller energistyring i denne version. Filter og alarm er kun visning. Ikke testet på fysisk CTS602.
