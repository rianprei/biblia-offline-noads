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
com.offline.bible.noads.xapk  sha256:45d79234f84a2b18ecb198a2be707f53c6873f9a3a26ab9cfd913832ea017c36
final-unsigned.apk            sha256:204c3fafa1b28b01a57c985e073377cb7a84a11d0532734b5132d0c6daab8049
```

O XAPK passou em `unzip -tq`, os 20 APKs têm a mesma assinatura debug v2/v3, o `manifest.json` tem `total_size` coerente e o banco PT mantém SHA-256 `a170061e0b4a6482b69d35d8a79037bbf579d081c4436c930b364def31c0ef40`.

## v1.1

Corrige o bloqueio PairIP/Google Play da v1.0. Verificação de integridade, licença, StartupLauncher, LicenseActivity e VMRunner foram neutralizados no smali. A v1.0 está substituída por esta versão.

## v1.2

Remove libpairipcore.so, libsigner.so e os 22 bytecode files PairIP do XAPK. A v1.1 está substituída por esta versão.
