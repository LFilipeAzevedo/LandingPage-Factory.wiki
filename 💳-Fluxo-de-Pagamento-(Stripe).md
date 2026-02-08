1. Frontend chama **/api/payment/create-checkout-session**.
2. Backend cria sessão no Stripe e retorna URL.
3. Cliente paga no ambiente seguro do Stripe.
4. Stripe envia evento **checkout.session.completed** para o Webhook (**/api/payment/webhook**).
5. Backend valida a assinatura e atualiza **users.plan_tier** para **'premium'**.