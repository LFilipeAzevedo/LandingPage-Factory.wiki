# **1. E-mails não chegam (Produção)**

* Erro: O Brevo bloqueia o envio se o remetente não for verificado.
* Solução: Verifique se a variável **EMAIL_USER **no Railway é EXATAMENTE igual ao e-mail listado como "Verificado" no painel do Brevo. Se você usar seu e-mail pessoal no Railway mas o Brevo esperar **contato@seusite.com**, o envio falhará silenciosamente ou com erro 400.

# **2. Erro "403 Forbidden" ao Logar**

* Causa: O sistema exige verificação de e-mail. Se o e-mail não chegou (item 1), o usuário fica travado.
* Solução Rápida (SQL): Acesse o banco de dados e rode: **UPDATE users SET is_verified = 1 WHERE email = 'usuario@email.com'**;

# **3. Webhook do Stripe não atualiza plano**

* Causa: Assinatura inválida (**STRIPE_WEBHOOK_SECRET** incorreto).
* Solução: O segredo do Webhook de Produção é diferente do de Teste. Gere uma nova chave no Dashboard do Stripe (Developers > Webhooks) e atualize no Railway.