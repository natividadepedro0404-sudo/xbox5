# 🚀 Guia de Hospedagem Unificada (Bot + Dashboard)

Agora o seu sistema é um só! O robô e o site funcionam juntos no mesmo endereço.

## 📋 Como funciona?
Você não precisa mais do Vercel. O link gerado pelo **Render** ou **Railway** abrirá o Dashboard e rodará o scanner ao mesmo tempo.

---

## 🔧 Passo Único: Hospedar na Nuvem

### 1. Colocar no GitHub
- Suba todos os códigos para um repositório no GitHub.

### 2. Configurar no Render.com (Grátis)
1. Crie uma conta no [Render.com](https://render.com).
2. Clique em **"New +"** -> **"Web Service"**.
3. Conecte seu repositório.
4. **IMPORTANTE**: Em "Environment Variables", adicione:
   - `DISCORD_TOKEN`: Seu token.
   - `WEBHOOK_URL`: Seu webhook.
   - `PORT`: `3000`
5. Clique em **Create Web Service**.

---

## 🌐 Como Usar
Assim que o deploy terminar, você receberá um link (ex: `https://seu-projeto.onrender.com`).
- **Ao abrir este link**: O Dashboard carregará e o robô iniciará automaticamente.
- **Botão de Scan**: Controle tudo pelo próprio site!

---

## 📝 Notas
- ✅ **Dynamic**: O site detecta a URL sozinho.
- ✅ **24/7**: Funciona sempre, mesmo com seu PC desligado.
- ⚡ **Simples**: Um único link para tudo.


