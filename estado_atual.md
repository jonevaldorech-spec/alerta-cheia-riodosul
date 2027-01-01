# Cheia — Rio do Sul (SC) — 2027-01-01 20:00 (local −03)

**Rio do Sul (DC-RS (Asthon Ponte Dom Tito)):** 4.72 m — **ATENÇÃO** · tendência subindo
- SDC-00013: 4.84 m · DC-RS Dom Tito: 4.72 m · offset medido DC-RS−SDC: -0.12 m
**Chuva 24h máx (drivers):** 34.9 mm
**EVENTO ATIVO:** 🔴 SIM

**🎯 MODO CRISTA (nowcast — chuva encerrada, réguas-líder viradas):** pico ~4.74 m → **ATENÇÃO** · crista já atingida/passando
- método: projeção da trajetória (decaimento linear da taxa, validado −0,03/+0,02 nos ev.15/16). Taxa atual -0.007 m/h (anterior 0.02 m/h) · chuva-driver 2h 0.8 mm/h
- réguas-líder: Pouso Redondo: virou · Trombudo Central: virou · Agrolandia: virou
- o v1.0 vira **TETO** (~3.6 m); o número acima é o nowcast e DECIDE o alerta.

**Pico estimado (v1.0 (TETO — modo crista ativo)):** ~3.6 m (banda p10–p90 3.1–4.1 m) → **Normal**
**Classe que dispara o alerta/e-mail: ATENÇÃO**
- baseline = VALE do ato: 2.95 m em 31/12 21:23 (DC-RS) · subida até agora 1.77 m
- chuva-jusante do ato: 13.5 mm (drivers (divergiu -23% das ancoras); soma horária desde o vale (23 h, cobertura 100%)) · chuva-acima 11.1 mm
- cj efetiva 20 mm = cj 13 + trânsito-acima 2 (fração de comportas aberta 0.44) + pluviômetro-ΔV 4 (ΔV do ato 6.2 hm³)
- sombra (cj_lat, c/ laterais): ~3.6 m (cj 12 mm · Δcj_lat−cj_v07 = -1.3 mm, n_laterais=4)
- modelo antigo v0.9 (conservador, sem crédito de retenção, chuva do ato): ~3.9 m → Normal (só comparação)

### Barragens no ato (desde o vale)

| Barragem | % no vale → agora | ΔV retido (hm³) | Fração aberta (média) | Comportas | Montante | Obs |
|---|---|---|---|---|---|---|
| Oeste | 2.32 → 8.56 | 6.2 | 0.38 | 3A/5F | 10.29 m |  |
| Sul | 0.0 → 0.0 | 0.0 | 0.50 | 3A/3F | 6.0 m |  |

## Chuva-jusante fundida DO ATO — soma horária desde o vale (23 h, cobertura 100%)

| Município | Chuva do ato (mm) |
|---|---|
| Rio do Sul | 21.1 |
| Laurentino | 18.2 |
| Taio | 17.0 |
| Aurora | 16.6 |
| Ituporanga | 14.6 |
| Rio do Oeste | 14.6 |
| Trombudo Central | 12.0 |
| Agrolandia | 11.8 |
| Agronomica | 11.8 |
| Pouso Redondo | 9.2 |
| Salete | 1.2 |

_Chuva-acima (contexto de barragem, fora do cj):_ Taio_montante 14.0, Rio do Campo 12.9, Alfredo Wagner 6.4

## Barragens (Asthon)

| Barragem | % uso | Comportas | Vertido | Montante | Medida em |
|---|---|---|---|---|---|
| Barragem Oeste Taió | 8.56 | 3A/5F | 0 | 10.29 m | 01/01 19:50 |
| Barragem Sul Ituporanga | 0.0 | 3A/3F | 0 | 6.0 m | 01/01 19:50 |

## Referência de nível — DC-RS Dom Tito (troca de datum)

Referência ATIVA: **DC-RS (Asthon Ponte Dom Tito)** · offset medido DC-RS−SDC: **-0.12 m** · fallback -0.08 m
- **A) SDC-00013:** baseline 3.03 m · pico v1.0 ~3.7 m (banda 3.2–4.2) → **Normal**
- **B) DC-RS Dom Tito:** baseline 2.95 m · pico v1.0 ~3.6 m (banda 3.1–4.1) → **Normal**
- **Δ pico (B − A): -0.10 m** · classe inalterada
- nível atual: SDC 4.84 m · DC-RS 4.72 m · Kanitz (checagem, offset→Dom Tito NÃO CALIBRADO): 5.48 m

## ⚠ Avisos desta coleta

- Sensores TRAVADOS (descartados na fusão): 00022 ()
