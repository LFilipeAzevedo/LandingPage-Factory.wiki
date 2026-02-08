# **Backend (Node.js + Express)**

* **/server/routes:** Controladores da API.

              * **auth.js:** Registro, Login e Recuperação de Senha.
              * **payment.js:** Integração com Stripe (Checkout, Portal, Webhook).
              * **admin.js:** Rotas protegidas de administração.

* **/server/db.js:** Singleton de conexão com SQLite. Gerencia migrações automáticas de tabela.
*** /server/services:** Lógica de negócios isolada (ex: **emailService.js**).


# Frontend (React + Vite)

* **/client/src/components:** Componentes UI reutilizáveis.

                    * **/Admin:** Área logada (Editor, Dashboard, Planos).
                    * **/Public:** Landing generated pages.


* **/client/src/context:** Gerenciamento de estado global (**AuthContext**).