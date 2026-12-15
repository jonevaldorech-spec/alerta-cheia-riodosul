# Cheia — Rio do Sul (SC) — 2026-12-15 05:30 (local −03)

**Rio do Sul (DC-RS (Asthon Ponte Dom Tito)):** 3.64 m — **Normal** · tendência subindo
- SDC-00013: 3.72 m · DC-RS Dom Tito: 3.64 m · offset medido DC-RS−SDC: -0.08 m
**Chuva 24h máx (drivers):** 35.0 mm
**EVENTO ATIVO:** 🔴 SIM

**🎯 MODO CRISTA (nowcast — chuva encerrada, réguas-líder viradas):** pico ~3.64 m → **Normal** · crista já atingida/passando
- método: projeção da trajetória (decaimento linear da taxa, validado −0,03/+0,02 nos ev.15/16). Taxa atual 0.017 m/h (anterior 0.049 m/h) · chuva-driver 2h 1.1 mm/h
- réguas-líder: Pouso Redondo: virou · Trombudo Central: virou · Agrolandia: subindo
- o v1.0 vira **TETO** (~3.0 m); o número acima é o nowcast e DECIDE o alerta.

**Pico estimado (v1.0 (TETO — modo crista ativo)):** ~3.0 m (banda p10–p90 2.5–3.5 m) → **Normal**
**Classe que dispara o alerta/e-mail: Normal**
- baseline = VALE do ato: 2.82 m em 14/12 15:09 (DC-RS) · subida até agora 0.82 m
- chuva-jusante do ato: 3.1 mm (drivers (divergiu -25% das ancoras); soma horária desde o vale (15 h, cobertura 100%)) · chuva-acima 4.5 mm
- cj efetiva 4 mm = cj 3 + trânsito-acima 1 (fração de comportas aberta 0.67) + pluviômetro-ΔV 0 (ΔV do ato 0.2 hm³)
- sombra (cj_lat, c/ laterais): ~3.0 m (cj 3 mm · Δcj_lat−cj_v07 = -0.2 mm, n_laterais=4)
- modelo antigo v0.9 (conservador, sem crédito de retenção, chuva do ato): ~3.2 m → Normal (só comparação)

### Barragens no ato (desde o vale)

| Barragem | % no vale → agora | ΔV retido (hm³) | Fração aberta (média) | Comportas | Montante | Obs |
|---|---|---|---|---|---|---|
| Oeste | 0.03 → 0.08 | 0.0 | 0.87 | 7A/1F | 3.55 m |  |
| Sul | 0.0 → 0.19 | 0.2 | 0.46 | 3A/3F | 8.3 m |  |

## Chuva-jusante fundida DO ATO — soma horária desde o vale (15 h, cobertura 100%)

| Município | Chuva do ato (mm) |
|---|---|
| Rio do Sul | 5.3 |
| Taio | 5.0 |
| Aurora | 4.0 |
| Agrolandia | 3.4 |
| Trombudo Central | 3.3 |
| Laurentino | 3.2 |
| Rio do Oeste | 2.6 |
| Agronomica | 2.6 |
| Pouso Redondo | 2.4 |
| Ituporanga | 1.9 |
| Salete | 0.0 |

_Chuva-acima (contexto de barragem, fora do cj):_ Rio do Campo 6.7, Alfredo Wagner 4.4, Taio_montante 2.4

## Barragens (Asthon)

| Barragem | % uso | Comportas | Vertido | Montante | Medida em |
|---|---|---|---|---|---|
| Barragem Oeste Taió | 0.08 | 7A/1F | 0 | 3.55 m | 15/12 05:25 |
| Barragem Sul Ituporanga | 0.19 | 3A/3F | 0 | 8.3 m | 15/12 05:25 |

## Referência de nível — DC-RS Dom Tito (troca de datum)

Referência ATIVA: **DC-RS (Asthon Ponte Dom Tito)** · offset medido DC-RS−SDC: **-0.08 m** · fallback -0.07 m
- **A) SDC-00013:** baseline 2.89 m · pico v1.0 ~3.0 m (banda 2.6–3.5) → **Normal**
- **B) DC-RS Dom Tito:** baseline 2.82 m · pico v1.0 ~3.0 m (banda 2.5–3.5) → **Normal**
- **Δ pico (B − A): +0.00 m** · classe inalterada
- nível atual: SDC 3.72 m · DC-RS 3.64 m

## ⚠ Avisos desta coleta

- Sensores TRAVADOS (descartados na fusão): 00022 (), 00171 (Taió (H))
