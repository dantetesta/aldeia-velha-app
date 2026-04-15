# 🌿 Aldeia Velha — Guia APK
# Autoria: Dante Testa (https://dantetesta.com.br) — 15/04/2026

O projeto está 100% preparado. Só falta instalar o Android Studio para compilar.

## Estrutura do Projeto
```
aldeia-velha-app/
├── www/
│   └── index.html          ✅ HTML otimizado (meta tags APK, Capacitor bridge)
├── android/                ✅ Projeto Android nativo gerado
│   └── app/src/main/
│       ├── AndroidManifest.xml     ✅ Permissões configuradas
│       └── res/xml/
│           └── network_security_config.xml  ✅ Segurança HTTPS
├── capacitor.config.json   ✅ Config do app (ID, nome, whitelist)
└── package.json            ✅ Dependências instaladas
```

## ✅ O que já está pronto
- Node.js v20 instalado via NVM
- Capacitor instalado (v7.x)
- Projeto Android nativo gerado
- HTML otimizado com meta tags para APK
- AndroidManifest com permissões de internet
- Segurança de rede configurada (apenas HTTPS)
- Capacitor Bridge para links externos
- capacitor.config.json com whitelist de domínios

## ⏳ O que falta: Instalar o Android Studio

### Passo 1 — Baixar Android Studio
Acesse: https://developer.android.com/studio
Clique em "Download Android Studio Meerkat"
Instale normalmente (arrastar para /Applications)

### Passo 2 — Instalar o Android SDK
Ao abrir o Android Studio pela primeira vez:
- Siga o "Setup Wizard"
- Aceite todas as licenças
- Ele instalará o SDK automaticamente em: ~/Library/Android/sdk

### Passo 3 — Compilar o APK (execute no Terminal)
```bash
# Ativar o Node.js
export NVM_DIR="$HOME/.nvm" && \. "$NVM_DIR/nvm.sh"

# Entrar na pasta do projeto
cd /Users/dantetesta/Downloads/RAMIRES1/aldeia-velha-app

# Sincronizar o HTML com o Android
npx cap sync android

# Compilar o APK
cd android && ./gradlew assembleDebug

# O APK estará em:
# android/app/build/outputs/apk/debug/app-debug.apk
```

### Passo 4 — Instalar no celular
1. Transfira o arquivo `app-debug.apk` para o celular
2. Ative "Fontes desconhecidas" nas Configurações do Android
3. Abra o arquivo APK para instalar
4. Pronto! O app "Aldeia Velha" estará instalado!

## 📱 Alternativa: Abrir no Android Studio
```bash
export NVM_DIR="$HOME/.nvm" && \. "$NVM_DIR/nvm.sh"
cd /Users/dantetesta/Downloads/RAMIRES1/aldeia-velha-app
npx cap open android
```
Isso abrirá o projeto no Android Studio onde você pode clicar no botão ▶️ Run para instalar direto no celular conectado via USB.

## 📦 APK de Release (Para distribuição)
Para gerar um APK assinado (distribuição fora da Play Store):
```bash
cd android && ./gradlew assembleRelease
```
APK em: android/app/build/outputs/apk/release/app-release-unsigned.apk

## ℹ️ Informações do App
- **ID do App:** br.com.aldeiavelha.guia
- **Nome:** Aldeia Velha
- **Versão:** 1.0.0
- **Min SDK:** Android 5.0 (API 22) — compatível com 99% dos celulares
- **Funciona offline:** Sim (exceto Guia IA e Clima ao vivo)
