# Kapix RCS Sender — registration cheat sheet

Paste-ready values for the Twilio **RCS Sender / Agent** registration
(Console → Messaging → Senders → RCS). URLs assume this site is published at
GitHub Pages: `https://itis-corp-com.github.io/kapix-site/`.

## Brand / business
- **Agent / brand name:** Kapix
- **Legal entity:** ITIS Corp
- **Contact email:** mrisney@itis-corp.com
- **Contact phone:** +1 808-646-5274
- **Website:** https://itis-corp-com.github.io/kapix-site/
- **Privacy policy:** https://itis-corp-com.github.io/kapix-site/privacy.html
- **Terms of service:** https://itis-corp-com.github.io/kapix-site/terms.html

## Agent visuals
- **Logo (224×224 PNG):** `assets/logo-224.png`
- **Banner / hero (1440×448 PNG):** `assets/banner-1440x448.png`
- **Brand color:** `#E0201F` (hibiscus red)

## Agent description (short)
> Kapix turns vehicle-incident reporting into a simple text conversation: it collects
> incident details, captures document photos, and provides a secure link to draw the
> accident scene, then compiles the report.

## Use case
- Conversational / two-way, user-initiated incident reporting for public safety.
- Not marketing. Not OTP-only.

## Sample conversation (for reviewers)
1. Agent: "Hi, let's report your incident. Were you driving?" [Yes] [Passenger]
2. User: "Yes"
3. Agent: "Please send a photo of your driver's license."
4. User: *(sends photo)*
5. Agent: "License received. Now tap to draw the accident scene." [Open diagram editor]
6. Agent: "Your report is complete."

## Opt-in / consent
> End users initiate the conversation by texting +1 808-646-5274 to begin an incident
> report, consenting to automated replies. Reply STOP to opt out, HELP for help. No
> messages are sent unless the user texts first.

## Attach to
- **Messaging service:** kapix-dialog (`MG7e4055ca353f75bc3692e17ef909caa9`)
- **SMS fallback number:** +1 808-646-5274 (already in the service)

## Notes
- The banner is a simple auto-generated placeholder (hibiscus on white) — swap for a
  designed 1440×448 graphic before launch if desired.
- RCS sender verification (Google + carriers) typically takes ~4–6 weeks. You can add a
  test device to preview cards before full launch.
