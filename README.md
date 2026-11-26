# Bíblia Sagrada — build offline sem ads/telemetria

XAPK privado: baixe em `Releases` neste repositório.

## Instalação

1. Desinstale a versão original `com.offline.bible`.
2. Baixe `com.offline.bible.noads.xapk` em Releases.
3. Instale com SAI / Split APK Installer (todos os splits são necessários).

A assinatura é debug, diferente da Play Store. Por isso a versão original precisa ser removida antes.

## Conteúdo

- Banco offline português preservado.
- API, download e login preservados.
- Ads, anúncios, publicidade, analytics, telemetria, attribution, spyware e SDKs publicitários removidos.

## Verificação

Arquivos publicados em Releases:

```text
com.offline.bible.noads.xapk  sha256:6834badeb0724aecbeb8c0324ebbae0639f5545596d89227cc2645bcdaa80daa
final-unsigned.apk            sha256:8ce081ccd388b22b0cf596fa5f7855008c0eed86373482a4cd65a5ec93c182b0
```

O XAPK passou em `unzip -tq`, os 20 APKs têm a mesma assinatura debug v2/v3, o `manifest.json` tem `total_size` coerente e o banco PT mantém SHA-256 `a170061e0b4a6482b69d35d8a79037bbf579d081c4436c930b364def31c0ef40`.
