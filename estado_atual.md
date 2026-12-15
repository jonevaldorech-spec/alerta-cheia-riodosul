# Cheia — Rio do Sul (SC) — 2026-12-14 21:30 (local −03)

**Rio do Sul (DC-RS (Asthon Ponte Dom Tito)):** 3.13 m — **Normal** · tendência subindo
- SDC-00013: 3.2 m · DC-RS Dom Tito: 3.13 m · offset medido DC-RS−SDC: -0.07 m
**Chuva 24h máx (drivers):** 33.0 mm
**EVENTO ATIVO:** 🔴 SIM

**🎯 MODO CRISTA (nowcast — chuva encerrada, réguas-líder viradas):** pico ~3.13 m → **Normal** · crista em ~0 h
- método: projeção da trajetória (decaimento linear da taxa, validado −0,03/+0,02 nos ev.15/16). Taxa atual 0.047 m/h (anterior 0.056 m/h) · chuva-driver 2h 0.0 mm/h
- réguas-líder: Pouso Redondo: subindo · Trombudo Central: virou · Agrolandia: virou
- o v1.0 vira **TETO** (~2.9 m); o número acima é o nowcast e DECIDE o alerta.

**Pico estimado (v1.0 (TETO — modo crista ativo)):** ~2.9 m (banda p10–p90 2.4–3.4 m) → **Normal**
**Classe que dispara o alerta/e-mail: Normal**
- baseline = VALE do ato: 2.82 m em 14/12 15:09 (DC-RS) · subida até agora 0.31 m
- chuva-jusante do ato: 2.0 mm (drivers (divergiu -33% das ancoras); soma horária desde o vale (7 h, cobertura 100%)) · chuva-acima 2.5 mm
- cj efetiva 3 mm = cj 2 + trânsito-acima 1 (fração de comportas aberta 0.64) + pluviômetro-ΔV 0 (ΔV do ato 0.2 hm³)
- sombra (cj_lat, c/ laterais): ~2.9 m (cj 2 mm · Δcj_lat−cj_v07 = -0.2 mm, n_laterais=4)
- modelo antigo v0.9 (conservador, sem crédito de retenção, chuva do ato): ~3.2 m → Normal (só comparação)

### Barragens no ato (desde o vale)

| Barragem | % no vale → agora | ΔV retido (hm³) | Fração aberta (média) | Comportas | Montante | Obs |
|---|---|---|---|---|---|---|
| Oeste | 0.03 → 0.08 | 0.0 | 0.87 | 7A/1F | 3.55 m |  |
| Sul | 0.0 → 0.19 | 0.2 | 0.40 | 3A/3F | 8.3 m |  |

## Chuva-jusante fundida DO ATO — soma horária desde o vale (7 h, cobertura 100%)

| Município | Chuva do ato (mm) |
|---|---|
| Rio do Sul | 4.1 |
| Taio | 3.6 |
| Aurora | 2.4 |
| Laurentino | 2.2 |
| Trombudo Central | 2.0 |
| Agronomica | 2.0 |
| Rio do Oeste | 1.8 |
| Pouso Redondo | 1.4 |
| Agrolandia | 1.4 |
| Ituporanga | 1.3 |
| Salete | 0.0 |

_Chuva-acima (contexto de barragem, fora do cj):_ Alfredo Wagner 3.8, Rio do Campo 2.5, Taio_montante 1.2

## Barragens (Asthon)

| Barragem | % uso | Comportas | Vertido | Montante | Medida em |
|---|---|---|---|---|---|
| Barragem Oeste Taió | 0.08 | 7A/1F | 0 | 3.55 m | 14/12 21:25 |
| Barragem Sul Ituporanga | 0.19 | 3A/3F | 0 | 8.3 m | 14/12 21:25 |

## Referência de nível — DC-RS Dom Tito (troca de datum)

Referência ATIVA: **DC-RS (Asthon Ponte Dom Tito)** · offset medido DC-RS−SDC: **-0.07 m** · fallback -0.07 m
- **A) SDC-00013:** baseline 2.89 m · pico v1.0 ~3.0 m (banda 2.5–3.5) → **Normal**
- **B) DC-RS Dom Tito:** baseline 2.82 m · pico v1.0 ~2.9 m (banda 2.4–3.4) → **Normal**
- **Δ pico (B − A): -0.10 m** · classe inalterada
- nível atual: SDC 3.2 m · DC-RS 3.13 m

## ⚠ Avisos desta coleta

- Sensores TRAVADOS (descartados na fusão): 00022 (), 00171 (Taió (H))
