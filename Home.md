# CoMSES Net Developer Wiki

## Ops FAQs

### Domain registrar
Domain registration is handled by nearlyfreespeech.net

### Email
Email from our apps are relayed through Sparkpost's SMTP relays under their free API plan. This is currently managed through Allen's user account so we should convert this to an org account with org admin access.

You can get good insight into why emails are not being received (or which emails are being sent by our apps) in the sparkpost dashboard under `Reports -> Message Events`. You can also manage Suppression Lists at `Lists -> Suppression Lists` (users get added here if they unsubscribe from our emails or mark them as spam so only do this with explicit consent from the user).





