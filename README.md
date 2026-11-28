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
com.offline.bible.noads.xapk  sha256:33e16071121e3a8b46276607d8a2849297c7ab7b0d71e9b8f160ff694e720b2a
final-unsigned.apk            sha256:0570050a28357cfc62db0ea46d078c53c5d09a638bfe8584b1f18aeeb5a3fe66
```

O XAPK passou em `unzip -tq`, os 20 APKs têm a mesma assinatura debug v2/v3, o `manifest.json` tem `total_size` coerente e o banco PT mantém SHA-256 `a170061e0b4a6482b69d35d8a79037bbf579d081c4436c930b364def31c0ef40`.

## v1.1

Corrige o bloqueio PairIP/Google Play da v1.0. Verificação de integridade, licença, StartupLauncher, LicenseActivity e VMRunner foram neutralizados no smali. A v1.0 está substituída por esta versão.

## v1.2

Remove libpairipcore.so, libsigner.so e os 22 bytecode files PairIP do XAPK. A v1.1 está substituída por esta versão.

## v1.4

Versão validada no aparelho: abre pela Play Store? não. Abre pelo ícone, exibe Bíblia em português, navega Gênesis 1 ↔ Gênesis 2, retorna do segundo plano sem novos crashes. Use esta versão.

## v1.5

Corrige o crash tardio do HomeLightUsageManager (getString nula). Teste de 4 aberturas/retornos sem novos data_app_crash. Use esta versão.

## v1.6

Build arm64-v8a para Android 16: libmmkv 64-bit, sem aviso de ABI deprecated, sem tela Google Play, sem crashes em teste de 27s. Use esta versão.
