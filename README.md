# Telegram → Bale Bridge (Cloudflare Workers)

👉 Persian README: [README_FA.md](README_FA.md)

A step-by-step guide to set up a bridge that forwards messages from Telegram channels to Bale using Cloudflare Workers.

---

## 1. Create Telegram Bot

1. Open **@BotFather** in Telegram  
2. Send `/newbot`  
3. Set name and username (must end with `_bot`)  
4. Copy the token  

Example:
```
7123456789:AAHxyz-abcdefghijklmnopqrstuvwxyz
```

⚠️ Keep this token secure.

5. Add the bot to your source channels (as admin or member)

---

## 2. Create Bale Bot

1. Open **@BaleBot**
2. Send `/newbot`
3. Copy the token
4. Add bot as admin to your Bale channel
5. Get channel ID (starts with `-100`)

---

## 3. Create Cloudflare Account

- Sign up at https://cloudflare.com  
- Free plan is enough  

---

## 4. Create KV Namespace

1. Go to Workers & Pages → KV  
2. Create namespace named:
```
KV
```

---

## 5. Create Worker

1. Workers & Pages → Create  
2. Create Worker  
3. Name it (e.g. `tel-to-bale`)  
4. Deploy  
5. Edit code and paste `worker.js`  
6. Deploy again  

---

## 6. Bind KV

1. Go to Worker Settings  
2. Add Binding → KV Namespace  
3. Variable name:
```
KV
```
4. Select your namespace  

---

## 7. Admin Panel

Open:
```
https://your-worker-name.workers.dev/admin
```

Default password:
```
Pouria123
```

Set:
- Telegram token  
- Bale token  
- Bale channel ID  
- Telegram source channels  

⚠️ Change password in code:
```js
const ADMIN_PASSWORD = "your_password";
```

---

## 8. Test

1. Click Run  
2. Send message in Telegram  
3. Run again  
4. Check Bale channel  

---

## 9. Cron (External)

Use https://cron-job.org

URL:
```
https://your-worker-name.workers.dev/cron
```

Schedule:
```
Every 5 minutes
```

---

## 10. Cron (Recommended)

Use Cloudflare Cron Triggers:

```
*/5 * * * *
```

---

## Done 🎉

Messages will now auto-forward from Telegram to Bale.

# Developer 
```
Pouria Hosseini

Telegram : @isPoori
```