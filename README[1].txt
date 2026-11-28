ZAKIR SPICES WEBSITE AI CHATBOT - DEPLOYMENT

This is a standalone chatbot bundle. It does not replace your full original website. Integrate index.html into your existing site by adding its chatbot HTML/CSS/JS (or use this index as a standalone test), while preserving the rest of your site's files.

IMPORTANT: AI and email are not activated until you configure Netlify environment variables:
- OPENAI_API_KEY = your API key
- (optional) OPENAI_MODEL = gpt-4o-mini
- RESEND_API_KEY = your Resend API key
- NOTIFY_EMAIL = email address where leads should be sent
- RESEND_FROM = optional verified sender address (Resend requires a verified domain for production sending)

DEPLOY:
1. Upload the entire bundle folder to a Git repository and connect it to Netlify (recommended, because it includes serverless functions). Set publish directory to the bundle root.
2. In Netlify site dashboard: Site configuration > Environment variables, add the keys above.
3. Redeploy after setting variables.
4. For Resend email, sign up at resend.com, obtain API key and verify your sender/domain. Until sender verification, email may only be test-limited.
5. Test chatbot and lead form.

Direct WhatsApp contact button: https://wa.me/917889916364

SECURITY: Do not put API keys into frontend HTML. This bundle keeps API keys in Netlify function environment variables. Please also review customer data/privacy practices before collecting personal details.

AI chat is powered by OpenAI API. Email notification uses Resend. WhatsApp is a direct user-initiated link (not automated WhatsApp API notifications).
