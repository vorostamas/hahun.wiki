A Home Assistant képes **felfedezni** és **automatikusan konfigurálni** számos ezközt amelyek ugyan azon a hálózaton vannak mint a Home Assistant.

Ezeknek az eszközöknek a listáját itt találod: [https://www.home-assistant.io/components/discovery/](https://www.home-assistant.io/components/discovery/)

Ezért a funkcióért a `discovery` komponens felel, ami alapértelmezetten be van kapcsolva. (Ez a config `configuration.yaml` fájlban található `discovery:` sor )

## Példa konfiguráció:
`configuration.yaml`:
```yaml
discovery:
  ignore:
    - sonos
    - samsung_tv
  enable:
    - homekit
```
## Konfigurációs értékek
- **ignore** (lista) (Nem kötelező) Egy lista azokról a platformokról amiket nem fog automatikusan felfedezni a `discovery`
- **enable** (lista) (Nem kötelező) Egy lista azokról a platformokról amelyeket szeretnénk hogy a `discovery` automatikusan felfedezzen.