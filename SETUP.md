# Souqify PRO – Setup (Roman Urdu)
1) Railway pe Dockerfile deploy karo. Env vars `.env.example` se copy karo.
2) n8n UI open → Import all workflows (JSON files) → credentials attach karo.
3) Google Sheet create karo (ProductIntake) aur `product_intake_sample.csv` ka structure follow karo.
4) Twilio WhatsApp Sandbox enable karo; WHATSAPP_TO me apna number E.164 format me.
5) Shopify Admin API token generate karo; scopes: read/write products, read orders.
6) Meta Ads: App + Business verify ke baad META_* env vars fill karo. Pehle **Ads – Launch with Approval** workflow ON rakho; fully auto scaling later ON karo.
